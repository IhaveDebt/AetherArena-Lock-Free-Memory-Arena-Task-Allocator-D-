import std.stdio;
import std.atomic;
import core.stdc.stdlib;
import core.stdc.string;

struct Block {
    void* memory;
    size_t size;
    shared bool inUse;
}

struct Arena {
    Block[] blocks;
    size_t blockSize;

    this(size_t blockCount, size_t blockSize) {
        this.blockSize = blockSize;
        blocks.length = blockCount;

        foreach (i; 0 .. blockCount) {
            blocks[i] = Block(
                malloc(blockSize),
                blockSize,
                false
            );
        }
    }

    void* alloc() {
        foreach (ref block; blocks) {
            if (!atomicLoad(block.inUse)) {
                if (atomicCas(block.inUse, false, true)) {
                    return block.memory;
                }
            }
        }
        return null;
    }

    void free(void* ptr) {
        foreach (ref block; blocks) {
            if (block.memory == ptr) {
                atomicStore(block.inUse, false);
                return;
            }
        }
    }

    void destroy() {
        foreach (block; blocks) {
            free(block.memory);
        }
    }
}

void simulatedTask(shared Arena* arena, int id) {
    auto mem = arena.alloc();
    if (mem is null) {
        writeln("Task ", id, " failed to allocate memory");
        return;
    }

    writeln("Task ", id, " acquired block");
    memset(mem, id, arena.blockSize);
    Thread.sleep(100.msecs);
    arena.free(mem);
    writeln("Task ", id, " released block");
}

void main() {
    shared Arena arena = Arena(4, 1024);

    import core.thread;
    Thread[] workers;

    foreach (i; 0 .. 10) {
        workers ~= new Thread({
            simulatedTask(&arena, i);
        });
    }

    foreach (w; workers) w.start();
    foreach (w; workers) w.join();

    arena.destroy();
    writeln("Arena shutdown complete.");
}
