# Note

- the `sed -i '5 i\GOARM := $(shell go env GOARM)' Makefile` line is to specify arm v7 by env;
- the change: `go build buildscripts/gen-ldflags.go` and `sed -i 's/^LDFLAGS := .*$/LDFLAGS := $(shell $(PWD)\/gen-ldflags)/' Makefile`: build the `gen-ldflags` before setting env, otherwise will build this for arm too, but travis runs on x86.