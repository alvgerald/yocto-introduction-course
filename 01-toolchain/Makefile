# Cross-compile a small app and its shared library for AArch64 Linux.
# Select the toolchain with CROSS_COMPILE, e.g.
#   make CROSS_COMPILE=aarch64-linux-gnu-   (Ubuntu/Debian cross toolchain)
#   make CROSS_COMPILE=aarch64-linux-       (Bootlin toolchain)

CROSS_COMPILE ?= aarch64-linux-gnu-
CC            := $(CROSS_COMPILE)gcc

CFLAGS  ?= -O2
CFLAGS  += -Wall -Wextra
PICFLAGS := -fPIC

APP     := hello
LIBNAME := message
LIB     := lib$(LIBNAME).so

# Find libmessage.so next to the executable at runtime, wherever it is copied.
# '$$ORIGIN' -> make passes $ORIGIN; single quotes stop the shell expanding it.
RPATH_LDFLAGS := -Wl,-rpath,'$$ORIGIN'

.PHONY: all clean

all: $(APP) $(LIB)

# Library object: position-independent code for a shared object.
message.o: message.c message.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c $< -o $@

# Link the shared library; the soname is recorded as its NEEDED name.
$(LIB): message.o
	$(CC) -shared -Wl,-soname,$(LIB) $(LDFLAGS) $^ -o $@

# Application object.
main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

# Link the app against the library by name (-L. -lmessage), not its source.
$(APP): main.o $(LIB)
	$(CC) $(LDFLAGS) $(RPATH_LDFLAGS) main.o -L. -l$(LIBNAME) -o $@

clean:
	rm -f $(APP) $(LIB) *.o
