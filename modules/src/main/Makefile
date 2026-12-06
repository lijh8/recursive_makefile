# build dynamic library with -fPIC -shared
CFLAGS   = -g # -O3 -fhardened -fPIC
CXXFLAGS = -g # -O3 -fhardened -fPIC
CPPFLAGS = -MMD -MP -I../foo # -DNDEBUG
LDFLAGS  = -L../foo # -fhardened -shared -static
LDLIBS   = -lfoo

CXXFLAGS += -std=c++23 -fmodules
CPPFLAGS += -Mno-modules
# 如果客户代码和模块代码不在同一个目录，客户代码需要指向模块生成的 gcm.cache 的正确位置
CXXFLAGS += '-fmodule-mapper=|@g++-mapper-server -r ../foo/gcm.cache'

ifneq ($(wildcard *.cpp),)
CC       = $(CXX) # link with CXX for .cpp
endif

# target name is basename of one of the source files
main: $(addsuffix .o,$(basename $(wildcard *.c *.cpp *.cppm)))
-include *.d
clean: ; rm -fr *.o *.d main
.PHONY: clean

# %.c++-module: ;
