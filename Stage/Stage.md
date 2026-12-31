# Stage

## Overview

Below is the blob of important but random notes.

## Blob

To learn differential geometry, read "Introduction to Manifolds" and then "Differential Geometry".
For Chemistry, read "Chemistry The Central Science".

h5bp - default nginx configuration.

After Tailwind, examine its headless UI components:
https://github.com/tailwindlabs/headlessui

https://master.dev/learn/react/
https://master.dev/courses/react-native-v3/
https://master.dev/courses/fullstack-app-codex/
https://master.dev/courses/blazingly-fast-js/
https://frontendmasters.com/courses/permission-systems/
https://frontendmasters.com/courses/realtime/
https://frontendmasters.com/courses/vite/
https://master.dev/courses/servers-node-js/
https://master.dev/courses/javascript-new-hard-parts/
https://frontendmasters.com/learn/browser-apis/
Web API Cookbook: Level Up Your JavaScript Applications 1st Edition.

https://www.youtube.com/playlist?list=PL3BR09unfgchRxdDws74aY4mlSk9eYGEs - C course.
OSSU online curriculum contains a guided learning on Operating Systems: Three Easy Pieces, and Computer Networks.
Build your own X github is also an interesting repo.
Tiny C projects - a book on the C programming language.
https://frontendmasters.com/courses/c-fundamentals/why-c-is-popular/
https://frontendmasters.com/courses/rust/
https://frontendmasters.com/courses/javascript-cpu-vm/
https://frontendmasters.com/courses/typescript-go-rust/

https://frontendmasters.com/courses/web3-smart-contracts/
https://www.youtube.com/watch?v=2pcm7ICRJKU - Solana Bootcamp.

https://frontendmasters.com/courses/mcp/

https://frontendmasters.com/courses/data-visualization/
https://frontendmasters.com/courses/web-audio/
https://frontendmasters.com/courses/vanilla-js-go/

The Art of Multiprocessor Programming 2nd Edition.
Advanced Programming in the UNIX Environment, 3rd Edition.
System Programming in Linux: A Hands-On Introduction by Stewart Weiss.
Hacking: The Art of Exploitation, 2nd Edition.

Prometheus: Up & Running: Infrastructure and Application Performance Monitoring by Julien Pivotto (Author), Brian Brazil (Author).

Tech blogs to read:

https://mitchellh.com/writing
https://carlosbecker.com/posts/
https://hamvocke.com/blog/
https://マリウス.com/
https://blog.parasrah.com/posts
https://martinheinz.dev/
blog.cloudflare.com
https://microapis.io/blog

https://github.com/fuodorov/yaalgorithms/ - some solutions to Yandex Praktikum Algorithms Course.
https://profi.ru/profile/ZaharovAV18/#prices - Yandex School of Data Analysis Private Tutor.
galtsev@yandex-team.ru - Yandex School of Data Analysis Computer Architecture Course Tutor.
https://www.youtube.com/watch?v=sbpCTjmw85g - Mathematics for Computer Science MIT course.
https://gitlab.com/Lipovsky/concurrency-course - Yandex School of Data Analysis Concurrency course.

https://youkn0wwho.academy/topic-list - CodeForces Problems List.
https://usaco.guide/ - learn C++ and use this resource for competitive programming journey.

I.
Algos 1.
ML 1.
Python.
Computer Architecture and OS 1.

II.
ML 2.
Statistics.
Computer Architecture and OS 2.
Concurrency.

III.
NLP.
CV.
Bayesian Methods in ML.
Distributed Systems.

IV.
RL.
Deep Learning.
Foundational LLM Knowledge.
Computer Networks.

Михеенко >> Техно Хаос
Михеенко >> Широкие Очерки

250 - Патрон;
500 - Патрон+;
1000 - Сир.

A Day Plan:

* "Practical Cryptography in Python" book.  -- Done.

* Build three most interesting JS projects.  -- 1/3 Done.
# TODO: Return to the text wrapping problem in a task tracker project.
# TODO: Make tasks draggable.
# TODO: Persist tasks in a local storage.

* "Microservices in Python" book. -- Finish after Crypto book.
* "Just use Postgres" book. -- Finish after Crypto book.

! After projects, Algoexpert.
! Examine your Udemy courses: Redis, Elastic, OpenTelemetry, JS algos.

master.dev Plan:

* Intro; -- Done.
* CSS on master.dev + CSS on Udemy; -- Later.
* JS + JS on Udemy + the JS book. -- Done + Later (advanced parts).
* TypeScript + the TypeScript book. -- Done.
* React + React on Udemy + the React book.
* NodeJS + the NodeJS book.

Python: для тех, кто уже в IT

Python: последний фронтир
Продвинутый пайтон.
Нюансы языка, популярные ошибки, советы из практики

# NOTE: tuple creation misconception: tuple_ = ("a") won't create a tuple.
# NOTE: no-comma string autoconcatenations: ("a" "b", "c") will create a tuple of two strings.
# NOTE: [4, 4, 4, 4] == (4, 4, 4, 4)  # False.
# NOTE: return and assert as functions.
# NOTE: obj .attr possibility.

# NOTE: Incomplete understanding of a context manager protocol: the return type.
# NOTE: The true reason for name mangling and why it doesn't work on already instantiated objects.
<!-- Late Binding Closures. Python looks up variables inside closures when the inner function is called, rather than when it is defined. Creating functions inside a loop (such as [lambda: i for i in range(3)]) results in every function referencing the final value of the loop variable. Fix this by capturing the current value with a default argument like lambda i=i: i. -->
Late binding closures happen because of how LEGB rule works, see your Python notes on it.
<!-- Shadowing Built-in Names. Naming a variable list, str, or id overwrites Python's built-in functions in the local scope. Calling str() later in that scope will raise a TypeError. -->
The same applies for module names: try creating a module with the same name as sys.
Tell them about module caching and a possibility of hot reloading.

<!-- Mutable Default Arguments. Default function arguments are evaluated only once when the function is defined, not each time it is called. Developers on Stack Overflow agree that passing a mutable default like a list (def func(items=[])) causes changes to persist across subsequent calls. Use None as the default and initialize the list inside the function instead. -->
<!-- Modifying a List (a dict or whatever) While Iterating. Adding or removing elements from a list during a for loop shifts element indices and causes items to be skipped. Build a new list using a list comprehension or iterate over a shallow copy (items[:]) instead. -->
# NOTE: copy vs deepcopy.
# NOTE: [[] * n] vs a for loop.
# NOTE: You don't realize that slicing creates a new copy.

# NOTE: The usage of or / and instead of if / else blocks.
# NOTE: Reinventing the wheel and not utilizing C built-in functions for optimized performance.
# NOTE: You are not embracing Python's philosophy and try to make Java out of it.

Проектируем HTTP REST API: HATEOAS, версионирование, защита
Гексагональная архитектура: Hexagonal, Repository, Unit of Work
Отказоустойчивая архитектура: Retries, Circuit Breaker, Backpressure
Проектируем сложную схему данных в PostgreSQL: JSON, даты, индексы
SQL: 10 опасных ошибок
Пишем ванильный фронтенд: HTML, CSS, TypeScript, соединяем с бекендом

Заметки, которые реально работают: .md
Python vs JavaScript: сравниваем и выбираем, что учить
OAuth

Хеширование: пароли, SHA256, bcrypt, argon, соль
Симметричное шифрование: AES, ключи, файлы
Ассиметричное шифрование: RSA, PEM, схемы генерации ключей
Цифровые подписи и сертификаты: HMAC, подписи, сертификаты
Как работает HTTPS + SSL/TLS?
Подключаем TLS-сертификат: CA, HTTPS, nginx
Окей, так что взломал AI в криптографии?
Безопасность веб-приложений: SOP, CORS, XSS, цифровые подписи и хэш-суммы
Как работает VPN?

Работа в IT: семь резюме одновременно?

PostgreSQL: архитектура, WAL, Shared Buffers
PostgreSQL: транзакции, ACID, MVCC, изоляция, блокировки
PostgreSQL: индексы, оптимизация SQL-запросов, селективность
PostgreSQL: репликация, бэкапы, безопасность
PostgreSQL: шардирование, консистентное хеширование, решардирование
PostgreSQL: JSON, hstore, расширения

Математика: логика и теория доказательств
Математика: множества, функции, отношения
Математика: индукция и рекурсия
Математика: комбинаторика, графы и FSM

Python, JavaScript, TypeScript, C, Bash, Rust.
