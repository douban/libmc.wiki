## Welcome to libmc

lib**mc** is a fast and lightweight memcached client library for C++/Python/Golang without any other dependencies in runtime. The internal part is written in C++. The Python wrapper is written mainly in Cython and the Golang wrapper is written mainly in cgo.

The python version of libmc can be considered as a drop in replacement for [libmemcached](http://libmemcached.org/libMemcached.html) and [python-libmemcached](https://github.com/douban/python-libmemcached).

Update: Golang version of libmc is now in beta, checkout [golibmc](https://github.com/douban/libmc/blob/master/src/golibmc.go).

## Overview

Internal classes:

```
               Client
                  | (1:1)
            ConnectionPool
                  | (1:N)
              Connection
           /      | (1:1)   \
BufferReader   Parser   BufferWriter
      | (1:N)
  DataBlock
```

* **Client**: top-level API for libmc
* **ConnectionPool**:
	1. dispatching different keys to different connections
	   according to key route(Consistent hashing)
	2. multiplexing on top of TCP connections
	3. collecting and merging results from TCP connections
* **Connection**: wrapper for TCP connection to each memcached server.
				 Each `Connection` has one `Parser`, one `BufferReader`,
				 and one `BufferWriter`. 
* **BufferReader**: buffer helper for receving buffer from memcached 				   server
* **BufferWritter**: buffer helper for sending buffer to memcached
                 server 
* **DataBlock**: wrapper for each continuous memory space 


## Table of Contents

* [Build and Installation](Build-and-installation)
* [Configuration](Configuration)
* [Features](Features)
* **Internal Details**
  * Memory Efficiency
    * [Pre-allocation in BufferReader](Pre-allocation-in-BufferReader)
    * [Use sendmsg instead of send](Use-sendmsg-instead-of-send)
    * [SmallVector for retrieval results](SmallVector-for-retrieval-results)
  * [TCP I/O multiplexing](TCP-I-O-multiplexing)
  * [Use itoa from rapidjson](Use-itoa-from-rapidjson)
  * [Security concern](Security-concern)
* **Developments**
  * [Memory check](Memory-check)
  * [Profiling](Profiling)
  * [Benchmark](Benchmark)

## ALSO SEE

Slide: [Reinventing the wheel: libmc](http://www.slideshare.net/MyauTsaiPan/reinventing-the-wheel-libmc)