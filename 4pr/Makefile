CC = gcc
AR = ar
CFLAGS = -std=c11 -Wall -Wextra -g -O0

LAB1 = 1lab/task1 1lab/task2 1lab/task3

.PHONY: all lab1
all: lab1

lab1: $(LAB1)

1lab/task1: 1lab/task1.o
	$(CC) $(LDFLAGS) -o $@ $^

1lab/task2 1lab/task3: %: %.o 1lab/libarray.a
	$(CC) $(LDFLAGS) -o $@ $^

1lab/libarray.a: 1lab/array_io.o 1lab/array_proc.o
	$(AR) rcs $@ $^

1lab/task2.o 1lab/task3.o: 1lab/array_io.h 1lab/array_proc.h
1lab/array_io.o: 1lab/array_io.h
1lab/array_proc.o: 1lab/array_proc.h

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@
