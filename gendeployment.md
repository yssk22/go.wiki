`gendeployment` is a command utility to wrap `dev_appserver.py` with updating `*.yml` files. 

This command looks up `Service` directory (`-service directory_name` option), where each of sub directories implement App Engine Service. Then, the command generates *.yaml files under `Deployment` directory (`-deployment directory_name` option).

## Service

A service must be implemented under `{Service}/{service_name}/` with the following minimum stub. 

```` golang
package service_name

import (
	"github.com/yssk22/go/gae/service"
)

// NewService returns a *Service for /
func NewService() *service.Service {
        // return *service.Service object
	s := service.NewServiceWithURLAndNamespace("service_name", "url", "namespace")
	return s
}
````

Then the generated code by `gendeployment` would use the `*service.Service` object initiated by `NewService()` function in the service directory.