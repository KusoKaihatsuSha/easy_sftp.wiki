**build without some data:**

go build -ldflags "-s -w" file.go

-s Omit the symbol table and debug information.

-w Omit the DWARF symbol table.

more https://golang.org/cmd/link/

**for exist exe:**

strip file.exe

