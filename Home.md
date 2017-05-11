# AjaxSource.commit status check wrongly forces PUT
## Fix publicized 20170510
Fix is in branch: bbito-save-pre-commit-status
* https://github.com/bbito/enyo/issues/2
* https://github.com/bbito/enyo/tree/29b0bea48410e51829809896bcfb08f4b47bc22b

The above can be a standalone fix, but there are more issues with `Collection.status` and `Model.status` that require further investigation and will be pursued in other branches so bbito-save-pre-commit-status can remain a possible PR candidate.

Note that comments starting with "//BB" should be stripped prior to PR and code should be double-checked for leading spaces since Enyo uses TAB indents.
