# go-encoding-vdf [![CI](https://github.com/frantjc/go-encoding-vdf/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/frantjc/go-encoding-vdf/actions) [![godoc](https://pkg.go.dev/badge/github.com/frantjc/go-encoding-vdf.svg)](https://pkg.go.dev/github.com/frantjc/go-encoding-vdf) [![license](https://img.shields.io/github/license/frantjc/go-encoding-vdf)](LICENSE)

[Go](https://go.dev) module to encode and decode Valve Data Format with a similar API to the Go standard library's `encoding/json`.

## Install

```sh
go get github.com/frantjc/go-encoding-vdf
```

## Use

```go
package main

import (
	"fmt"

	vdf "github.com/frantjc/go-encoding-vdf"
)

const appManifestContents = `"AppState"
{
	"appid"		"10"
	"name"		"Counter-Strike"
}
`

type appManifest struct {
	AppState struct {
		AppID int    `vdf:"appid"`
		Name  string `vdf:"name"`
	}
}

func main() {
	var manifest appManifest
	if err := vdf.Unmarshal([]byte(appManifestContents), &manifest); err != nil {
		panic(err)
	}

	fmt.Printf("%d: %s\n", manifest.AppState.AppID, manifest.AppState.Name)
	// 10: Counter-Strike

	manifest.AppState.Name = "Counter-Strike 1.6"

	b, err := vdf.Marshal(&manifest)
	if err != nil {
		panic(err)
	}

	fmt.Print(string(b))
}
```

Objects decode into structs, maps and `any`; strings decode into strings, numbers, bools and `encoding.TextUnmarshaler`s. Quoted and unquoted tokens, `\n` `\t` `\\` `\"` escapes and `//` comments are supported. Platform conditionals such as `[$WIN32]` are accepted but not evaluated.
