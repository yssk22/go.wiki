# Datastore generator

## Signature usage

````Go

// @datastore
type MyEntity struct {
	ID                  string             `json:"id" ent:"key"`
	Digit               int                `json:"digit"`
	Desc                string             `json:"desc"`
	ContentBytes        []byte             `json:"content_bytes" ent:"search"`
	SliceType           []string           `json:"slice_type"`
	BoolType            bool               `json:"bool_type" ent:"search"`
	FloatType           float64            `json:"float_type" ent:"search"`
	CreatedAt           time.Time          `json:"created_at"`
	UpdatedAt           time.Time          `json:"updated_at" ent:"timestamp"`
	CustomType          types.RGB          `json:"custom_type"`
	Location            appengine.GeoPoint `json:"location" ent:"search"`
}
````

## Generated file

`./generated_datastore.go` is generated with the following interface, struct, functions. 

- `(*Entity) NewKey(context.Context) *datastore.Key` -- a function returns *datastore.Key for the given object.  
- `EntityReplacer` -- an interface to define the behavior of replacement of the entity object.
- `EntityKind` -- a struct to operate type-safe CRUD for Entity objects.
- `EntityQuery` -- a struct to operate type-safe query for Entity objects.
- `EntityIterator`-- a struct for the iteration of query results by EntityQuery.

## EntityKind

A struct type to operate the *Entity objects. No fields are exported and you can just get the object by `NewEntityKind()` function, then call `Get|GetMulti|Put|PutMulti|Delete|DeleteMulti|Replace|ReplaceMulti`. The struct functions are type-safe wrappers for `github.com/yssk22/go/gae/datastore` functions, and github.com/yssk22/go/gae/datastore.CRUDOption is available to specify the behavior of operations. 

### EntityReplacer

When using `Replace|ReplaceMulti`, they actually call `Get|GetMulti` and `Put|PutMulti`. Replacer is an interface to inject between `Get` and `Put` to replace the fields. 

### Get or GetMulti Result

the original `Get|GetMulti` functions in the datastore library use the pointer of the entity arguments (`*Entity`) and returns `datastore: no such entity` when the entity specified by the key is not found. The generated `Get|GetMulti` of EntityKind should not return an error but returns `nil` for `*Entity` instead so that you can simplify the error check and handle actual datastore access error only when these functions returns an `error` object.  

## EntityQuery

A struct type to build the datastore query and process. The struct has functions to build query parameters in type safe way. These functions are actually the wrappers of `github.com/yssk22/go/gae/datastore`, but usually have `[Eq|Le|Lt|Ge|Gt]XXX(value type)` signature, for example, `EqDigit(v int)` and support function chaining so the actual query code will look like as follows:

````Go
keys, values, err := NewEntityQuery().LeDigit(2).GtUpdatedAt(xtime.MustParse("1996/10/30")).GetAll(ctx)
````

### ViaKeys()

type EntityQuery has a function called `ViaKeys`, which would help to reduce datastore large operations for queries. When using this function, the query actually call the datastore API with `Keys Only` option, which is counted as datastore small operation, and then call `func (*EntityKind) GetMulti()` with the returned datastore keys. `GetMulti` would work with memcache keys by default so that the actual object fetch procedure may not hit the datastore directly. 

