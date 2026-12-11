all: build

########################################################################
##                             GOLANG                                 ##
########################################################################

# If GOPATH isn't defined then set its default location.
ifeq (,$(strip $(GOPATH)))
GOPATH := $(HOME)/go
else
# If GOPATH is already set then update GOPATH to be its own
# first element.
GOPATH := $(word 1,$(subst :, ,$(GOPATH)))
endif
export GOPATH

# The contents of the generated files depend on the Go release used to
# build the protoc plugins: the plugins format their output with the
# go/format package they were compiled against, and its comment
# formatting differs between Go releases. Build the plugins with a
# pinned toolchain, whatever Go release is installed, so that everyone
# (and CI) generates identical files. When changing this version,
# regenerate the bindings in the same change.
# Only set GO_TOOLCHAIN_VER if it has an empty value.
ifeq (,$(strip $(GO_TOOLCHAIN_VER)))
GO_TOOLCHAIN_VER := go1.26.11
endif


########################################################################
##                             PROTOC                                 ##
########################################################################

# Only set PROTOC_VER if it has an empty value.
ifeq (,$(strip $(PROTOC_VER)))
PROTOC_VER := 25.2
endif

PROTOC_OS := $(shell uname -s)
ifeq (Darwin,$(PROTOC_OS))
PROTOC_OS := osx
endif

PROTOC_ARCH := $(shell uname -m)
ifeq (i386,$(PROTOC_ARCH))
PROTOC_ARCH := x86_32
else ifeq (arm64,$(PROTOC_ARCH))
PROTOC_ARCH := aarch_64
endif

PROTOC_ZIP := protoc-$(PROTOC_VER)-$(PROTOC_OS)-$(PROTOC_ARCH).zip
PROTOC_URL := https://github.com/protocolbuffers/protobuf/releases/download/v$(PROTOC_VER)/$(PROTOC_ZIP)
PROTOC_TMP_DIR := .protoc
PROTOC := $(PROTOC_TMP_DIR)/bin/protoc

# The plugins are installed next to protoc instead of into the user's
# GOBIN, so that a plugin built by some other Go release is never
# picked up, and the user's own copies are left alone.
PLUGIN_BIN := $(abspath $(PROTOC_TMP_DIR)/bin)
GO_INSTALL := GOBIN="$(PLUGIN_BIN)" GOTOOLCHAIN=$(GO_TOOLCHAIN_VER) \
	go install

$(PLUGIN_BIN)/protoc-gen-go: ../../go.mod Makefile
	$(GO_INSTALL) google.golang.org/protobuf/cmd/protoc-gen-go
$(PLUGIN_BIN)/protoc-gen-go-grpc: Makefile
	$(GO_INSTALL) google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.3.0

$(PROTOC):
	-mkdir -p "$(PROTOC_TMP_DIR)" && \
	  curl -L $(PROTOC_URL) -o "$(PROTOC_TMP_DIR)/$(PROTOC_ZIP)" && \
	  unzip "$(PROTOC_TMP_DIR)/$(PROTOC_ZIP)" -d "$(PROTOC_TMP_DIR)" && \
	  chmod 0755 "$@"
	stat "$@" > /dev/null 2>&1

PROTOC_ALL := $(PLUGIN_BIN)/protoc-gen-go \
	$(PLUGIN_BIN)/protoc-gen-go-grpc $(PROTOC)

########################################################################
##                              PATH                                  ##
########################################################################

# Update PATH with PLUGIN_BIN. This enables the protoc binary to
# discover the protoc-gen-go and protoc-gen-go-grpc binaries
export PATH := $(PLUGIN_BIN):$(PATH)


########################################################################
##                              BUILD                                 ##
########################################################################
CSI_PROTO := ../../csi.proto
CSI_PKG_SUB := csi
CSI_GO := $(CSI_PKG_SUB)/csi.pb.go
CSI_GRPC := $(CSI_PKG_SUB)/csi_grpc.pb.go

# This recipe generates the go language bindings
$(CSI_GO) $(CSI_GRPC): $(CSI_PROTO) $(PROTOC_ALL)
	@mkdir -p "$(@D)"
	$(PROTOC) -I../.. --go-grpc_out=$(CSI_PKG_SUB) --go_out=$(CSI_PKG_SUB) \
		--go_opt=paths=source_relative --go-grpc_opt=paths=source_relative \
		"$(<F)"

build: $(CSI_GO) $(CSI_GRPC)

clean:
	go clean -i ./...
	rm -rf "$(CSI_PKG_SUB)"

clobber: clean
	rm -fr "$(PROTOC_TMP_DIR)"

.PHONY: clean clobber
