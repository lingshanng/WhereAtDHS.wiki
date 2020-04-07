Quick Access Codes

### Capella
(kubernetes-settings) `./scripts/update_dev_container_to_latest Capella`

`./bin/kubernetes/migrate`

`sudo yarn generate:private-api`


### WebApp
(kubernetes-settings) `./scripts/update_dev_container_to_latest WebApp`

`./scripts/dev-build-image.sh`

`./scripts/dev-restart.sh`

(marina-bay) `yarn gql:schema && yarn gql`
(sentosa) `yarn update-graphql-type`
``````
### Others
(Capella) `./bin/kubernetes/rebuild`

(Capella) `./bin/kubernetes/reset`

`yarn install`

Check pod status ⇒ `kubectl get po -A`