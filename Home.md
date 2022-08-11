Welcome to the vastflow wiki!

init_db.go，sync和atomic两个原语(atomic在sync包下)控制了防止并发启动db，一个不行么
```
initDbLock sync.Mutex

initDbDone uint32
atomic.LoadUint32(&initDbDone)
```

job_unit.go，就是对


