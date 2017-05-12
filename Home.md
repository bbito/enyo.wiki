# AjaxSource.commit status check wrongly forces PUT
## Fix publicized 20170510
http://forums.enyojs.com/discussion/comment/10737/#Comment_10737

Fix is in branch: bbito-save-pre-commit-status
* https://github.com/bbito/enyo/issues/2
* https://github.com/bbito/enyo/tree/29b0bea48410e51829809896bcfb08f4b47bc22b

The above can be a standalone fix, but there are more issues with `Collection.status` and `Model.status` that require further investigation and will be pursued in other branches so bbito-save-pre-commit-status can remain a possible PR candidate.

Note that comments starting with "//BB" should be stripped prior to PR and code should be double-checked for leading spaces since Enyo uses TAB indents.

# Ongoing analysis of `Collection.status` and `Model.status`
## enyo/States reference
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/States.js

* NEW: 0x0001, //1
* DIRTY: 0x0002, //2
* CLEAN: 0x0004, //4
* DESTROYED: 0x0008, //8
* FETCHING: 0x0010, //16
* COMMITTING: 0x0020, //32
* DESTROYING: 0x0040, //64
* ERROR_COMMITTING: 0x0080, //128
* ERROR_FETCHING: 0x0100, //256
* ERROR_DESTROYING: 0x0200, //512
* ERROR_UNKNOWN: 0x0400, //1024
* BUSY: 0x0010 | 0x0020 | 0x0040, //112
* ERROR: 0x0080 | 0x0100 | 0x0200 | 0x0400, //1920
* READY: ~(0x0008 | 0x0010 | 0x0020 | 0x0040 | 0x0080 | 0x0100 | 0x0200 | 0x0400) //-2041
## Initial status values
### `Collection.status`
Set in the `Collection` kind definition:
```
status: States.READY,
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L350 
### `Model.status`
Set in the `Model` kind definition:
```
status: States.NEW | States.CLEAN,
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L254 
## Document Everywhere that States.* is used
Note that there is a different usage of `States` in LightPanels that should be omitted from this analysis.

### AjaxSource.commit
```
opts.method = (model.status & States.NEW) ? 'POST': 'PUT';
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/AjaxSource.js#L77

### Collection kind definition
```
status: States.READY,
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L350

### Collection.commit
```
// if the current status is not one of the error states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L877

```
// set the state
this.set('status', (this.status | States.COMMITTING) & ~States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L898

```
} else if (this.status & States.ERROR) this.errored(this.status, opts);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L902

### Collection.fetch
```
// if the current status is not one of the error states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L929

```
// set the state
this.set('status', (this.status | States.FETCHING) & ~States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L950

```
} else if (this.status & States.ERROR) this.errored(this.status, opts);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L954

### Collection.destroy
```
// if the current status is not one of the error states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L992

```
this.set('status', (this.status | States.DESTROYING) & ~States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1036

```
} else if (this.status & States.ERROR) this.errored(this.status, opts);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1039

```
// set the final resting state of this collection
this.set('status', States.DESTROYED);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1051
### Collection.committed
```
// clear the state
if (!this._waiting) {
	this.set('status', (this.status | States.READY) & ~States.COMMITTING);
}
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1128
### Collection.fetched
```
// clear the state
if (!this._waiting) {
	this.set('status', (this.status | States.READY) & ~States.FETCHING);
}
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1172
### Collection.errored
```
if (isNaN(stat) || !(stat & States.ERROR)) stat = States.ERROR_UNKNOWN;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1206

```
// if it has changed give observers the opportunity to respond
this.set('status', (this.status | stat) & ~States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1209

### Collection.clearError
```
return this.set('status', States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1225

### Model kind definition
```
status: States.NEW | States.CLEAN,
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L254 

### Model.commit
```
// if the current status is not one of the error or busy states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L373

```
// set the state
this.status = this.status | States.COMMITTING;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L394

### Model.fetch
```
// if the current status is not one of the error or busy states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L426

```
// set the state
this.status = this.status | States.FETCHING;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L447
### Model.destroy
```
// if the current status is not one of the error states we can continue
if (!(this.status & (States.ERROR | States.BUSY))) {
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L487

```
this.status = this.status | States.DESTROYING;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L531

```
} else if (this.status & States.ERROR) this.errored(this.status, opts);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L534

```
this.status = States.DESTROYED;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L548

### Model.set
```
// we add dirty as a value of the status but clear the CLEAN bit if it
// was set - this would allow it to be in the ERROR state and NEW and DIRTY
if (!fetched) this.status = (this.status | States.DIRTY) & ~States.CLEAN;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L657

### Model.fetched
```
// clear the FETCHING and NEW state (if it was NEW) we do not set it as dirty as this
// action alone doesn't warrant a dirty flag that would need to be set in the set method
if (!this._waiting) this.status = this.status & ~(States.FETCHING | States.NEW);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L810
### Model.committed
```
// we need to clear the COMMITTING bit and DIRTY bit as well as ensure that the
// 'previous' hash is whatever the current attributes are
this.previous = utils.clone(this.attributes);
this.status = (this.status | States.CLEAN) & ~(States.COMMITTING | States.DIRTY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L848

### Model.errored
```
if (isNaN(stat) || (stat & ~States.ERROR)) stat = States.ERROR_UNKNOWN;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L888

```
// correctly set the current status and ensure we clear any busy flags
this.status = (this.status | stat) & ~States.BUSY;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Model.js#L891

### StateSupport.clearError
```
this.status = this.status & ~States.ERROR;
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/StateSupport.js#L40

### StateSupport.isError
```
return !! ((isNaN(status) ? this.status : status) & States.ERROR);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/StateSupport.js#L55

### StateSupport.isBusy
```
return !! ((isNaN(status) ? this.status : status) & States.BUSY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/StateSupport.js#L70
### StateSupport.isReady
```
return !! ((isNaN(status) ? this.status : status) & States.READY);
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/StateSupport.js#L85

### Test files at /test/tests/ Collection.js & Model.js
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/test/tests/Collection.js

https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/test/tests/Model.js

## StateSupport methods are not used internally in the Enyo framework:
### StateSupport.clearError is overloaded in Collection.js: Collection.clearError
```
clearError: function () {
	return this.set('status', States.READY);
},
```
https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/Collection.js#L1224

