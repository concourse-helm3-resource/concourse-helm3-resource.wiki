# Our pipelines

We're using this resource in our pipelines something like this:

```yaml
resource_types:
- name: helm-image
  type: docker-image
  source:  # our docker images live in GCR
    password: |
      {
        "json": "lots_of_json"
      }
    username: _json_key
    repository: eu.gcr.io/blah-blah-blah/concourse-helm3

resources:
- name: helm
  icon: ship-wheel
  type: helm-image
  source:
    cluster_ca: somebase64string==
    cluster_url: https://123.123.123.123
    token: somelongtoken

- name: helm-charts
  icon: ship-wheel
  type: git
  source:
    uri: git@github.com:foo/concourse-helm-charts.git
    branch: master
    private_key: |
      -----BEGIN OPENSSH PRIVATE KEY-----
      akey
      -----END OPENSSH PRIVATE KEY-----

jobs:
- name: some-tests
  plan:
  - get: helm-charts
  - put: helm
    params:
      chart: helm-charts/postgres
      release: metadata/postgres-identifier.file
      values: helm-charts/postgres/values.yaml
      override_values:
      - key: postgreshost
        path: metadata/postgres-identifier.file

  - task: run-tests
    run: foo bar

  - put: helm
    params:
      delete: true
      release: metadata/postgres-identifier.file
```

This hopefully provides some context for the changes I've made here.