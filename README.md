
A composite workflow to call actions/checkout pinned to a specific version.  


Typical use is as follows:

```yml
name: Main

...

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      ...

      uses: cyber-dojo/pinned-checkout
      with:
        fetch-depth: 1
...
```
