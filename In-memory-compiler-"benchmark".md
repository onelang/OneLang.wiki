This is not really a good benchmark of the in-memory compilers, but at least it gives a glance where it helps.

Testing method: I used my WSL on my Windows 10 machine.
* with in-memory compilers measurements: ran `./compiler_backend.py`, opened `http://127.0.0.1:8000/` with the [HelloWorld input](https://github.com/koczkatamas/onelang/blob/master/input/HelloWorld.ts) and modified some value 7 times. I threw out the first two results (warmup) and took an average about the other measurements
* without in-memory compilers measurements: ran `./compiler_backend.py --noInMemoryCompilation` instead, everything else was as previously

There are a lot of problems with this of course, for example the browser only opens 6 connections at once, but this does not count into the compilation time actually, and of course running 6 compilers at the same time wants to use more than 100% CPU, so they will slow down each other.

Also good to know that starting a new process in WSL is really slow. So the speed up probably does not matter that much in a native environment...

<center>

| language | in-memory<br>compilation | normal<br>compilation | speed up |
| -------- | -----------------------: | --------------------: | -------: |
| Perl | 610 ms (*) | 749 ms | 1.22x |
| Swift | 3857 ms (*) | 4799 ms | 1.25x |
| C++ | 4669 ms (*) | 7793 ms | 1.7x |
| Go | 1957 ms (*) | 4929 ms | 2.5x |
| **C#** | 273 ms | 6002 ms | **22x** |
| **Ruby** | 33 ms | 769 ms | **23x** |
| **Java** | 284 ms | 7342 ms | **26x** |
| **JavaScript** | 38 ms | 1535 ms | **40x** |
| **TypeScript** | 176 ms | 7843 ms | **44x** |
| **Python** | 15 ms | 844 ms | **56x** |
| **PHP** | 19 ms | 1991 ms | **105x** |

</center>

(*) Does not support in-memory compilation actually, but still runs faster because other compilers require less resources (eg. CPU), so it has more.