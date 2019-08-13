```
.PHONY: all clean

all: ./mex$(EXE)
	./mex$(EXE)
	
C = mex.cpp
H = mex.hpp

./mex$(EXE): $(C) $(H)
	$(CXX) $(CXXFLAGS) -o $@ $(C) $(L)
```