Welcome to the vastflow wiki!

这一次只是整理有关db的几个文件，暂时不涉及andes框架的调度逻辑，当然涉及调度的查询、更新、持久化

init_db.go，sync和atomic两个原语(atomic在sync包下)控制了防止并发启动db，一个不行么
```
initDbLock sync.Mutex

initDbDone uint32
atomic.LoadUint32(&initDbDone)
```

job_unit.go，就是对JobUnit表封装的增查改，改是更新心跳为最新时间或者更新unit状态

job_unit_heart.go，
```
	heartOnce   = sync.Once{}
	checkOnce   = sync.Once{}
	shrinkOnce  = sync.Once{}
```
```
	go heartOnce.Do(heart)
	go checkOnce.Do(checkOtherIfDead)
	go shrinkOnce.Do(checkShrink)
```
persist_db.go，就是对FlowWater和VastFlow两个表的更新和查询，这里没有插入，
定义了几个关键常量：
```
	FlowAction  = "vast_flow_action"（这三个基本没有使用）
	FlowObject  = "vast_flow_object"
	FlowProject = "vast_flow_project"

	flowTypeCommon   = "common"（这几个是flow类型）
	flowTypeParallel = "multi"（注意，这个是parallel）
	flowTypeBasin    = "basin"
	flowTypeAtlantic = "atlantic"

	rootParent = "andes"
```

persist_manager.go，
saveDraw，并且buildFlows之后批量插入FlowWater和VastFlow记录，
load，从vf.WaterId开始load，然后load各种stream，之后各种draw，
用了反射，
```
	atlanticName := reflect.TypeOf(at).Elem().Name()

		riverName := reflect.TypeOf(v).Elem().Name()
		switch v.(type) {
		case *ParallelRiver:
		case *RiverBasin:
		default:（对应flowTypeCommon   = "common"）
```

```
	iStream := reflect.New(stream).Interface()
```

queue.go，主要是对JobQueue的增删改查，包括换unit，如果其他节点心跳没了，将该节点的job的unit置空和JobWaiting，下次重新fetch，
还有流控的逻辑，主要是对一个计数的加1，减1，主体逻辑在job_wnd.go文件里面，
```
	flowWnd.Lock()
	flowWnd.Dec()
	flowWnd.Unlock()
```
job状态，
```
	JobWaiting = "waiting"
	JobRunning = "running"
	JobFailed  = "failed"
	JobSuccess = "success"
```

-----------------------------------------------------
下面是框架的逻辑功能，
stream.go，
状态常量：
```
	stateInit    streamState = 0
	stateRunning streamState = 1
	stateCycling streamState = 2
	stateSuccess streamState = 3
	stateFail    streamState = 4
```









