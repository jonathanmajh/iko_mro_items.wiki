# Workers
This is most likely the hardest part of the app to understand. In JS, a worker is a way of multithreading your code, allowing you to separate costly tasks from the main UI thread. This way the app won’t freeze every time you try searching a database. It is different from an async function, which still runs in the main thread.

Workers are created by first initializing a "WorkerHandler" object (view "common.js") and then calling worker.work('functionName', callback).

Workers can’t access the UI thread, so you won’t be able to access the DOM from a function within the "worker.js" file. Here is a (simplified) diagram of how it works.

![Untitled Diagram drawio](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/53e1f8f9-f3cf-4251-85cc-3ad395fae616)

## A couple notes:
A worker is NOT an asyncronous function. A worker runs parallel to the main thread, so worker code is executed at the same time as the code in the main thread. As a result you can't use _`await`_ on a worker, and instead must supply a function to the callback parameter.