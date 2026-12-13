# sub-makefile
# build dynamic library with -fPIC -shared
# fully static link with archive -static
CFLAGS   = -Wall -Wextra # -g -O3 -fhardened -std=c11 -fPIC
CXXFLAGS = -Wall -Wextra # -g -O3 -fhardened -std=c++11 -fPIC
CPPFLAGS = -MMD -MP -I../foo # -DNDEBUG
LDFLAGS  = -L../foo # -static -shared
LDLIBS   = -lfoo

ifneq ($(wildcard *.cpp),)
CC       = $(CXX) # link with CXX for .cpp
endif

LDFLAGS  += -Wl,-rpath,'$$ORIGIN/../foo:$$ORIGIN/../lib'

# echo | gcc -O3 -dM -E - | grep FORTIFY
# make BUILD_TYPE=SANITIZE
BUILD_TYPE_UPPER = $(shell printf '%s' '$(BUILD_TYPE)' | tr '[:lower:]' '[:upper:]')
ifeq ($(BUILD_TYPE_UPPER),)
# empty by default
else ifeq ($(BUILD_TYPE_UPPER),SANITIZE)
SANITIZE = -fsanitize=address,undefined
CFLAGS   += -g $(SANITIZE)
CXXFLAGS += -g $(SANITIZE)
LDFLAGS  += $(SANITIZE)
else ifeq ($(BUILD_TYPE_UPPER),DEBUG)
CFLAGS   += -g
CXXFLAGS += -g
else ifeq ($(BUILD_TYPE_UPPER),RELEASE)
CFLAGS   += -O3 -fhardened
CXXFLAGS += -O3 -fhardened
LDFLAGS  += -fhardened
else
$(error Unknown BUILD_TYPE: '$(BUILD_TYPE)'. Use SANITIZE, DEBUG, or RELEASE)
endif

# make LINK_TYPE=DYNAMIC
LINK_TYPE ?= DYNAMIC
ifeq ($(LINK_TYPE),STATIC)
LDFLAGS  += -static
else ifneq ($(LINK_TYPE),DYNAMIC)
$(error Unknown LINK_TYPE: $(LINK_TYPE). Use DYNAMIC or STATIC)
endif

target   = main

# target name is basename of one of the source files
$(target) : $(addsuffix .o,$(basename $(wildcard *.c *.cpp)))

-include *.d
clean : ; rm -f *.o *.d $(target)
.PHONY : clean
