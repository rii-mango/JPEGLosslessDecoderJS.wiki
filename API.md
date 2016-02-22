<a name="jpeg"></a>
## jpeg : <code>\*</code> &#124; <code>Object</code>
jpeg

**Kind**: global variable  

* [jpeg](#jpeg) : <code>\*</code> &#124; <code>Object</code>
    * [.lossless](#jpeg.lossless) : <code>\*</code> &#124; <code>Object</code>
        * [.Decoder](#jpeg.lossless.Decoder) : <code>function</code>
            * [.decompress(buffer, [offset], [length])](#jpeg.lossless.Decoder+decompress) ⇒ <code>ArrayBufer</code>

<a name="jpeg.lossless"></a>
### jpeg.lossless : <code>\*</code> &#124; <code>Object</code>
jpeg.lossless

**Kind**: static property of <code>[jpeg](#jpeg)</code>  

* [.lossless](#jpeg.lossless) : <code>\*</code> &#124; <code>Object</code>
    * [.Decoder](#jpeg.lossless.Decoder) : <code>function</code>
        * [.decompress(buffer, [offset], [length])](#jpeg.lossless.Decoder+decompress) ⇒ <code>ArrayBufer</code>

<a name="jpeg.lossless.Decoder"></a>
#### lossless.Decoder : <code>function</code>
The Decoder constructor.

**Kind**: static property of <code>[lossless](#jpeg.lossless)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| xDim | <code>number</code> | size of x dimension |
| yDim | <code>number</code> | size of y dimension |
| numComp | <code>number</code> | number of components |
| numBytes | <code>number</code> | number of bytes per component |

<a name="jpeg.lossless.Decoder+decompress"></a>
##### decoder.decompress(buffer, [offset], [length]) ⇒ <code>ArrayBufer</code>
Returns decompressed data.

**Kind**: instance method of <code>[Decoder](#jpeg.lossless.Decoder)</code>  

| Param | Type |
| --- | --- |
| buffer | <code>ArrayBuffer</code> | 
| [offset] | <code>number</code> | 
| [length] | <code>number</code> | 

