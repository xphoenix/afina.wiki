# Кооперативная многозадочность - epoll
Цель задания - написать операции ввода-вывода для корутин из прошлого ДЗ

# Задача
Реализовать network модуль на основе корутин. Для этого нужно:
- скопировать ```st_nonblocking``` реализацию
- добавить ее сборку в ```network/CMakeLists.txt```
- добавить опцию коммандной строки в функцию main

Логика работы сетевого модуля должна быть следующей:
- При запуске сервера, создать корутину, которая будет делать ```accept```
  - Для этого нужно написать функицию, которая сделает системный вызов accept, а при невозможности - заблокирует корутину
- Когда принято новое входящие соединение, создать новую корутину для его обслуживания
  - Для этого нужно написать пару реализацию ```read``` и ```write```, так, чтобы они делали соответствующие системные вызовы, а при невозможности этого - блокирвали вызывающую корутину

Движок ```coroutine/Engine``` принимает аргументом специальную функцию, которая будет вызвана при блокировке всех существующих корутин. Это соответствует ситуации, когда все возможные операции ввода-вывода в существующих сокетах обработаны. В этот момент нужно вызвать epoll_wait и дождать, пока система сообщит о готовности каких-то сокетов к работе.

Когда это произойдет, нужно разблокировать корутины, заблокированные в сокете и выйти из функции unblocker, ```Engine``` запустит одну из свободных корутин

Примерный код, может выглядеть вот так:
```
struct socket_info {
    void *coroutine;
    int result_code;
}

// Gets called by Engine once all coroutines gets blocked. As coroutine is only get blocked inside read/write/accept 
// operations it means that we did all possible IO on non-blocking sockets. Now it is time to call epoll_wait.
//
// Once operation system tells that some sockets is ready to continue IO it just needs to unblock corresponding
// coroutines then Engine will just schedule one of it and continue to IO (see Engine#idle_context)
void unblocker() {
   n = epoll_wait(....);
   for (auto i = 0; i < n; i++) {
      socket_info *ptr = (socket_info *)events[i].data.ptr;
      _engine.unblock(ptr->coroutine);
   }
}

// Emulates blocking IO for coroutine. With using it whole afina logic code
// becomes same as in Blocking IO homework
int co_read(int sock, char *buf, int max_size) {
    int r = 0;
    do {
       while ((r = read(sock, buf, max_size) > 0) {
          // do something
       }

       // socket is gonna block!
       if (errno == EWOULDBLOCK) {
           socket_info *info = register_in_epoll(sock, _engine.current_routine);
           // Current coroutine stops execution until been unblocked by unblocker!
           _engine.block();
           
           // Here are could only appear once unblocker (epoll_wait) allows us to continue
           // in socker_info->result could be some arguments passed from epoll_event for example
       }
    } while (....);
}

void main_network_thread_run() {
   socket = create_server_socket();
   _engine.start(accept_coroutine, socket);
}
```

# Тесты
Тесты руками