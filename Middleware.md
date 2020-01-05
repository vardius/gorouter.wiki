Passing middleware as follow `A, B, C` will result in `A(B(C( handler )))` where handler is your handler method.

1. [Global Middlewares](#global-middlewares)
2. [Method Middlewares](#method-middlewares)
3. [Route Middlewares](#route-middlewares)

## Global Middlewares
```go
package main

import (
	"fmt"
	"log"
	"time"
	"net/http"

        "github.com/vardius/gorouter"
        "github.com/vardius/gorouter/v4/context"
)

func logger(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
    t1 := time.Now()
    next.ServeHTTP(w, r)
    t2 := time.Now()
    log.Printf("[%s] %q %v\n", r.Method, r.URL.String(), t2.Sub(t1))
  }

  return http.HandlerFunc(fn)
}

func example(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
	//do smth
    next.ServeHTTP(w, r)
  }

  return http.HandlerFunc(fn)
}

func Index(w http.ResponseWriter, r *http.Request) {
    fmt.Fprint(w, "Welcome!\n")
}

func Hello(w http.ResponseWriter, r *http.Request) {
    params, _ := context.Parameters(r.Context())
    fmt.Fprintf(w, "hello, %s!\n", params.Value("name"))
}

func main() {
	//apply middlewares to all routes
	//can pass as many as you want
    router := gorouter.New(logger, example)
    /* ./main.go:47:13: cannot use Index (type func(http.ResponseWriter, *http.Request)) as type http.Handler in 
       argument to router.GET:
        func(http.ResponseWriter, *http.Request) does not implement http.Handler (missing ServeHTTP method)
       ./main.go:48:13: cannot use Hello (type func(http.ResponseWriter, *http.Request)) as type http.Handler in 
       argument to router.GET:
        func(http.ResponseWriter, *http.Request) does not implement http.Handler (missing ServeHTTP method)
    */
    router.GET("/", Index)
    router.GET("/hello/{name}", Hello)

    log.Fatal(http.ListenAndServe(":8080", router))
}
```
## Method Middlewares
```go
package main

import (
	"fmt"
	"log"
	"time"
	"net/http"

        "github.com/vardius/gorouter"
        "github.com/vardius/gorouter/v4/context"
)

func logger(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
    t1 := time.Now()
    next.ServeHTTP(w, r)
    t2 := time.Now()
    log.Printf("[%s] %q %v\n", r.Method, r.URL.String(), t2.Sub(t1))
  }

  return http.HandlerFunc(fn)
}

func example(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
	//do smth
    next.ServeHTTP(w, r)
  }

  return http.HandlerFunc(fn)
}

func Index(w http.ResponseWriter, r *http.Request) {
    fmt.Fprint(w, "Welcome!\n")
}

func Hello(w http.ResponseWriter, r *http.Request) {
    params, _ := context.Parameters(r.Context())
    // fmt.Printf(%v, params)
    // output: []
    fmt.Fprintf(w, "hello, %s!\n", params.Value("name"))
}

func main() {
    router := gorouter.New()

    router.GET("/", http.HandlerFunc(Index))
    router.GET("/hello/{name}", http.HandlerFunc(Hello))

	//apply middlewares to all routes with GET method
	//can pass as many as you want
    router.USE("GET", "", logger, example)

    log.Fatal(http.ListenAndServe(":8080", router))
}
```
## Route Middlewares
```go
package main

import (
	"fmt"
	"log"
	"time"
	"net/http"

        "github.com/vardius/gorouter"
        "github.com/vardius/gorouter/v4/context"
)

func logger(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
    t1 := time.Now()
    next.ServeHTTP(w, r)
    t2 := time.Now()
    log.Printf("[%s] %q %v\n", r.Method, r.URL.String(), t2.Sub(t1))
  }

  return http.HandlerFunc(fn)
}

func example(next http.Handler) http.Handler {
  fn := func(w http.ResponseWriter, r *http.Request) {
	//do smth
    next.ServeHTTP(w, r)
  }

  return http.HandlerFunc(fn)
}

func Index(w http.ResponseWriter, r *http.Request) {
    fmt.Fprint(w, "Welcome!\n")
}

func Hello(w http.ResponseWriter, r *http.Request) {
    params, _ := context.Parameters(r.Context())
    fmt.Fprintf(w, "hello, %s!\n", params.Value("name"))
}

func main() {
    router := gorouter.New()
    router.GET("/", http.HandlerFunc(Index))
    router.GET("/hello/{name}", http.HandlerFunc(Hello))

	//apply middlewares to route and all it children
	//can pass as many as you want
    router.USE("GET", "/hello/{name}", logger, example)

    log.Fatal(http.ListenAndServe(":8080", router))
}
```