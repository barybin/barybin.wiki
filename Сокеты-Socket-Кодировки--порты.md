### Проброс порта внутрь сети через NAT в Linux
https://www.opennet.ru/base/net/nat_redirect.txt.html

### ОТличный пример чата 
https://notes.shichao.io/unp/ch5/


https://simpledevcode.wordpress.com/2016/06/16/client-server-chat-in-c-using-sockets/

https://www.thegeekstuff.com/2011/12/c-socket-programming/?utm_source=feedburner

https://www.thecrazyprogrammer.com/2017/06/socket-programming.html

https://www.programminglogic.com/example-of-client-server-program-in-c-using-sockets-and-tcp/

https://www.binarytides.com/server-client-example-c-sockets-linux/

http://www.tenouk.com/Module41a.html

https://simpledevcode.wordpress.com/2016/06/16/client-server-chat-in-c-using-sockets/
### Документация
https://www.geeksforgeeks.org/socket-programming-cc/


### Sockets - Server & Client - 2018
http://www.bogotobogo.com/cplusplus/sockets_server_client.php

#Simple TCP server with multiple clients C/unix - РАБОТАЕТ
https://stackoverflow.com/questions/16328118/simple-tcp-server-with-multiple-clients-c-unix



#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netdb.h>

void error(const char *msg) {
    perror(msg);
    exit(1);
}

int main(int argc, char *argv[]) {
    int sockfd, newsockfd, portno;
    socklen_t clilen;
    char buffer[256];
    struct sockaddr_in serv_addr, cli_addr;
    int n;
    if (argc < 2) {
         fprintf(stderr, "ERROR, no port provided\n");
         exit(1);
    }
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd < 0)
         error("ERROR opening socket");
    bzero((char *) &serv_addr, sizeof(serv_addr));
    portno = atoi(argv[1]);
    serv_addr.sin_family = AF_INET;
    serv_addr.sin_addr.s_addr = INADDR_ANY;
    serv_addr.sin_port = htons(portno);
    if (bind(sockfd, (struct sockaddr *) &serv_addr, sizeof(serv_addr)) < 0)
        error("ERROR on binding");
    listen(sockfd, 5);
    clilen = sizeof(cli_addr);
    //Below code is modified to handle multiple clients using fork
    //------------------------------------------------------------------
    int pid;
    while (1) {
         newsockfd = accept(sockfd, (struct sockaddr *) &cli_addr, &clilen);
         if (newsockfd < 0)
                error("ERROR on accept");
         //fork new process
         pid = fork();
         if (pid < 0) {
              error("ERROR in new process creation");
         }
         if (pid == 0) {
            //child process
            close(sockfd);
            //do whatever you want
            bzero(buffer, 256);
            n = read(newsockfd, buffer, 255);
            if (n < 0)
                error("ERROR reading from socket");
            printf("Here is the message: %s\n", buffer);
            n = write(newsockfd, "12345678900987654321", 20);
            if (n < 0)
                 error("ERROR writing to socket");
            close(newsockfd);
          } else {
             //parent process
             close(newsockfd);
          }
    }
    //-------------------------------------------------------------------
   return 0;
}


### Много потоковые
https://notes.shichao.io/unp/ch5/
https://www.binarytides.com/socket-programming-c-linux-tutorial/
https://codereview.stackexchange.com/questions/166167/c-linux-tcp-client-server-socket-wrapper
http://lokiastari.com/blog/2016/04/08/socket-programming-in-c-version-1/
https://www.linuxquestions.org/questions/programming-9/client-server-chat-program-4175415420/

### Перевод статьи
https://rtfm.co.ua/c-sokety-i-primer-modeli-client-server/

### github.com
https://github.com/hassanyf/Simple-Server-and-Chat-Program

# Кодировки http://kvodo.ru/tablitsa-cp866.html

http://en.cppreference.com/w/cpp/locale/codecvt_byname

https://www.cprogramming.com/tutorial/unicode.html

http://www.cyberforum.ru/c-linux/thread631749.html

http://www.cyberforum.ru/cpp-linux/thread852885.html

man 3 iconv
libicu
libenca
libiconv
есть, <stdlib.h>.

// setlocale+mbstowcs+wcstombs.








