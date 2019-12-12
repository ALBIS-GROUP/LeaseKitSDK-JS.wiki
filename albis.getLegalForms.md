<a name="Albis+getLegalForms"></a>

## albis.getLegalForms() ⇒ <code>Object</code>
getLegalForms() get a map of all legal forms (needed for lessee data)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An object with legal forms and their respective IDs  
### Example 
```js
albis.getLegalForms()
```
Returns:
```
[
    {
        "text": "GmbH",
        "id": 1,
        "crefo": "LEFO-DE-10"
    },
    {
        "text": "GmbH & Co KG",
        "id": 2,
        "crefo": "LEFO-DE-900"
    },
    {
        "text": "AG",
        "id": 3,
        "crefo": "LEFO-DE-11"
    },
    {
        "text": "KG",
        "id": 4,
        "crefo": "LEFO-DE-8"
    }

    ... 
]
```