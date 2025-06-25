At first, I just wanted my folders to be organized in a way that was **enforced by code**, not by sheer discipline and the hope I’d remember
my own naming rules. But that alone wasn’t enough to push me into building a whole damn system. I didn’t start this project just to make
file access prettier. What really lit the fire ?

I needed to **externalize media processing to separate services**, each running custom task logic. File transfer had to happen over HTTP —
but that meant I absolutely needed a way to **isolate incoming data**, keep it **scoped**, and protect the main library from **accidental or
partial writes**.

That’s where **isolated contexts** came in.

Every task gets its **own isolated storage context** — think of it as a temporary, scoped workspace with explicitly granted access. Each
context has a name (basically a directory), so external tools can safely write into it. Once the task is done, the context is **committed**
to the library — or thrown away entirely.

No more corrupted storage. No more "wait, did this file get half-uploaded before the crash ?"

> Please note that the scope of the project is just to provide a way to manage your file, not checking their content or providing security. That is **your** responsibility.