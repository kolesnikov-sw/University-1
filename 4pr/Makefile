CC = gcc
AR = ar
CFLAGS = -std=c11 -Wall -Wextra -g -O0

LAB1 = 1lab/task1 1lab/task2 1lab/task3

LAB2 = 2pr/task1 2pr/task2 2pr/task3
SHARED = 3pr/libarray.so 3pr/libmatrix.so

.PHONY: all lab1 lab2 lab3 libs clean
all: lab1 lab2 lab3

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

lab2: $(LAB2)

2pr/task1 2pr/task2: %: %.o
	$(CC) $(LDFLAGS) -o $@ $^

2pr/task3: 2pr/task3.o 2pr/libstrio.a
	$(CC) $(LDFLAGS) -o $@ $^

2pr/libstrio.a: 2pr/string_io.o
	$(AR) rcs $@ $^

2pr/task3.o 2pr/string_io.o: 2pr/string_io.h

lab3: 3pr/app

3pr/app: 3pr/main.o 3pr/load.o | $(SHARED)
	$(CC) $(LDFLAGS) -o $@ $^ -ldl

3pr/main.o 3pr/load.o: 3pr/load.h

libs: $(SHARED)

$(SHARED): %: %.1
	ln -sfn $(notdir $<) $@

$(SHARED:%=%.1): %: %.0
	ln -sfn $(notdir $<) $@

$(SHARED:%=%.1.0): 3pr/lib%.so.1.0: 3pr/%.o
	$(CC) $(LDFLAGS) -shared -Wl,-soname,lib$*.so.1 -o $@ $<

3pr/array.o 3pr/matrix.o: %.o: %.c 3pr/work.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -fPIC -c $< -o $@

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

clean:
	$(RM) $(LAB1) $(LAB2) 3pr/app 1lab/*.o 2pr/*.o 3pr/*.o \
		1lab/libarray.a 2pr/libstrio.a $(SHARED) $(SHARED:%=%.1) $(SHARED:%=%.1.0)
