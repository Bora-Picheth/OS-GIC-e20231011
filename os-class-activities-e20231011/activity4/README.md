# Class Activity 4 — Shared File API

- **Student Name:** Bora Picheth
- **Student ID:** e20231011
- **Partner Name:** Bora Picheth 2
- **Partner Student ID:** e20231011
- **Server Machine Owner:** Bora Picheth
- **Server IP Address:** 172.21.175.150 (WSL2 Ubuntu address)

> **Test setup:** In these runs the server, Student A's client and Student B's client ran in separate terminals on one machine (`ROG-STRIX`, WSL2 Ubuntu). The clients connected over TCP to the server's IP address, and both client loops were started at the same time.

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 1
- **What happened:** All 20 requests were handled, but 19 updates were lost. Each client got its own server thread, and all the threads read `0` from the file before any of them wrote. After the 200 ms sleep, each thread wrote `0 + 1`, so every client was told `Score is now 1`. Repeating the test gave the same result, because the 200 ms sleep makes the race window very large.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 20
- **What changed after adding mutex:** Only one thread at a time can read, increment and write the file, so the score goes 1, 2, 3, ... 20 with no lost updates. The order of A and B requests is still unpredictable, but the total is correct in every run. The cost is time: the updates now run one after another, taking about 20 × 200 ms = 4 seconds.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 1
- **What happened:** This is the same race condition as in Task 1. Each request runs in a new Java thread, all the threads read the old score `0` during the same 200 ms window, and each one writes `1` over the others' work.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 20
- **What changed after adding synchronized:** `updateScore()` can only be executed by one thread at a time. Each thread reads the value written by the previous one, so the score increases by exactly one per request and always ends at 20.

---

## Questions

1. **Why should clients send requests to the server instead of writing the file directly?**
   > The server becomes the single place that controls the file. Clients on other machines do not need access to the file, and they cannot corrupt it or skip the rules. It also makes synchronization possible: a mutex only works between threads of one process, so it could not protect a file that many separate client programs write directly.

2. **Why does the server still have a race condition before mutex or `synchronized`?**
   > The server creates one thread per client, so several threads run `update_score()` at the same time. The update is not atomic: it is a read, an increment and a write. If two threads read the same old value before either one writes, both write the same new value and one update is lost.

3. **In the C++ fixed version, what does `std::lock_guard<std::mutex>` protect?**
   > It protects the critical section in `update_score()`: reading `shared_score.txt`, incrementing the score, writing it back and printing the log line. The lock is acquired when the `lock_guard` is created and released automatically when it goes out of scope at the end of the function, even if an exception is thrown.

4. **In the Java fixed version, what does `synchronized` protect?**
   > It protects the whole `updateScore()` method, so the read-increment-write sequence on the file is done by one thread at a time. Because the method is `static`, the lock used is the one belonging to the `ScoreServerSync.class` object, which all the client threads share.

5. **Why is the final score expected to be 20 when Student A sends 10 requests and Student B sends 10 requests?**
   > The file starts at 0 and every request adds exactly 1, so 10 + 10 = 20. The order of the requests does not matter. A lower result means that some updates were lost.

6. **What could happen if two separate servers update the same file at the same time?**
   > The race condition would come back, even if both servers use a mutex or `synchronized`. Those locks exist only inside one process, so each server would lock its own mutex without seeing the other's. Both could read the same old score and overwrite each other, or one could read the file while the other has just emptied it to write. To fix this we would need a lock shared between processes, such as a file lock (`flock()` / `FileLock`), or a single server or database that owns the data.

---

## Reflection

> Both languages solve the problem in the same way: only one thread may be in the critical section at a time. In C++ the lock is explicit: I declare a `std::mutex` and choose the scope it covers with `std::lock_guard`, which unlocks automatically when the scope ends. In Java the lock is built into the language: adding `synchronized` to the method is enough, and the JVM acquires and releases the lock. C++ makes it clear which mutex protects which data, while Java is shorter but hides which object is being locked.
>
> This activity showed that putting a server in front of a shared file is not enough by itself, because a multithreaded server can still race with itself. The whole read-modify-write sequence must be protected, not only the write. It also showed the trade-off: the unsafe servers replied faster but gave 1 instead of 20, while the synchronized servers made requests wait but were always correct.
