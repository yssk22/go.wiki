`gendeployment` is a command utility to wrap `dev_appserver.py` with updating `*.yml` files. 

This command looks up `Service` directory (`-service directory_name` option), where each of sub directories implement App Engine Service. Then, the command generates *.yaml files under `Deployment` directory (`-deployment directory_name` option).

## Service

A service must be implemented under `{Service}/{service_name}/` with the following minimum stub. 

````
package service_name

import (
	"github.com/yssk22/go/gae/service"
	"github.com/yssk22/sites/speedland.net/gae/common"
)

// NewService returns a *Service for /
func NewService() *service.Service {
	s := common.NewServiceWithURLAndNamespace("default", "", "")
	return s
}
````
