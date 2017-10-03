Welcome to the listd wiki!

**What:**
listd is an interpreter I developed for educational purposes and is based upon a dialect of Lisp called Scheme. The interpreter is written in C++ and allows you to evaluate Scheme code within C++ or interact with through a REPL.

**Who:**
Anybody who (like me) likes to experiment with programming languages. 

**Why:**
Because because I enjoy both C++ and Lisp and that makes listd the best of two world! My goal was to set out and develop a scriptable language for use in C++.

**Why not:**
There isn't any garbage collection which pretty much makes it useless for solving real world problems. Also the language really should be considered as a toy experiment to learn from. For solving real world problems check out GNU Guile at: http://www.gnu.org/software/guile/ 

**How:**

On a 64-bits Linux machine: 

    $ tar -xvf Listd.tar

    $ cd Listd 

    $ make && make clean

    $ ./listd 

    % (define (fib n) (if (<= n 2) 1 (+ (fib (- n 1)) (fib (- n 2)))))

    example 

    % (fib 36) 

    14930352