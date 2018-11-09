# API generator

## Signature usage

```` Go
// @api path=/path/to/{param1}/{param2}/ format=query
func getMethodName(
    ctx context.Context, 
    param1 string, 
    param2 string, 
    query RequestParameters,
) (*ResponseObject, error) {
    // API logic implementation here
}
````

## Generated file

`./generated_apis.go` is generated with `SetupAPI(r *web.Router)` function

## Path Parameters

Path parameters can be defined with `{paramName}` in the `path` argument. These parameters are passed to arguments as string. 

## Query / Form / JSON request parameters

Query, form, or json request parameters (specified by @api format=xxx, `query`(GET|DELETE) or `form`(POST|PUT) is by default) can be passed in the last argument with a typed struct. The struct can have any typed fields with the following basic rules. 

- bool or *bool
- string or *string
- int or *int
- float64 or *float64
- time.Time or *time.Time
- struct or *struct 
- slice of a struct
- pointer of a struct

### Parameter field mapping

The mapping is based on the field tag, `json:"field_name"`. If omitted, the snake case of field name is used for it's parameter field name.

```` Go
type RequestParameter struct {
   MyField   string `json:"itsmyfield"` // parameter field name is 'itsmyfiled'
   YourField string                     // parameter field name is 'your_filed'
}
````

### Required validation

If the fields in the struct has the field tag `validate:"required"` then, the generated code will check the parameter field before invoking the @api function. 

```` Go
type RequestParameter struct {
   MyField   string `validate:"required"` // if a request doesn't contain "my_field" parameter, then returns 400. 
}
````

### Custom Validation

If the struct implements api.Validatable, then generated code will run the validation func before invoking the @api function.

```` Go
type RequestParameter struct {
}

func (r *RequestParameter) Validate(ctx context.Context, errors api.FieldErrorCollection) error {
    // field specific validation to tell the client how to fix.
    errors.Add("int_val", validator.Int().Min(0).Max(10).Validate(r.IntVal))

    return nil // return a general error if non field validation results in an error
}
````
