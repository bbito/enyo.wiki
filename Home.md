# AjaxSource.commit status check wrongly forces PUT
## Fix publicized 20170510
Fix is in branch: bbito-save-pre-commit-status
* https://github.com/bbito/enyo/issues/2
* https://github.com/bbito/enyo/tree/29b0bea48410e51829809896bcfb08f4b47bc22b

The above can be a standalone fix, but there are more issues with `Collection.status` and `Model.status` that require further investigation and will be pursued in other branches so bbito-save-pre-commit-status can remain a possible PR candidate.

Note that comments starting with "//BB" should be stripped prior to PR and code should be double-checked for leading spaces since Enyo uses TAB indents.

# Ongoing analysis of `Collection.status` and `Model.status`
## enyo/States reference (https://github.com/enyojs/enyo/blob/aed402eded3bb5db1027c6fb7a4667856261a943/src/States.js)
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
