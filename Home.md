## Welcome to libmc

lib**mc** is a fast and lightweight memcached client library for C++/Python/Golang without any other dependencies in runtime. The internal part is written in C++, and the Python wrapper and Golang wrapper are written mainly in Cython and cgo.

The python version of libmc can be considered as a drop in replacement for [libmemcached](http://libmemcached.org/libMemcached.html) and [python-libmemcached](https://github.com/douban/python-libmemcached).

Update: Golang version of libmc is now in beta, checkout [golibmc](https://github.com/douban/libmc/blob/master/src/golibmc.go).


## Features

* [Server aliases support](Server-aliases-support)
* Memory efficient
* TCP I/O multiplexing
* Lazy-connecting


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


## Internal Details

##### Dynamic memory allocation and memory-copy are slow, so we tried our best to avoid them. 

* Memory Efficiency
  * [Pre-allocation in BufferReader](Pre-allocation-in-BufferReader)
  * [Use sendmsg instead of send](Use-sendmsg-instead-of-send)
  * [SmallVector for collecting results](SmallVector-for-collecting-results)
* [Use itoa from rapidjson](Use-itoa-from-rapidjson)
* [Security concern](Security-concern)
## Developments

* [Memory check](Memory-check)
* [Profiling](Profiling)
* [Benchmark](Benchmark)

## ALSO SEE

Slide: [Reinventing the wheel: libmc](http://www.slideshare.net/MyauTsaiPan/reinventing-the-wheel-libmc)