CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc
CFLAGS := -Wall -Wextra -O2

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o $@

libmessage.so: message.o
	$(CC) -shared message.o -o $@

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $@

clean:
	rm -f hello libmessage.so main.o message.o

.PHONY: all clean
