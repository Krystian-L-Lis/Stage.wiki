## Definition
_Extends `Debug.I_Debug`_

### `Cap(): UDINT`
Returns the maximum list size.

### `Length(): UDINT`
Returns number of items.

### `GetByPos(IN UDINT nPos, OUT I_Signal iSignal): Results.Result`
Get signal by its position within the list. If `iSignal = 0` then this method return `None`. 

### `GetByTag(IN Tags.I_Tag iTag, OUT I_Signal iSignal, OUT UDINT nPos): Results.Result`
Get signal by its unique `Tag` if the collection owns it. Extracting by tag is always O(1) operation. If the collection is not owner of a given `Tag` then it returns `None`. 

### `GetExtender(): SignalListExtender`


### `IsReleased(): BOOL`
### `Release(): SignalListExtender`