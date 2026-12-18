# west update v1

## Usage

```yaml
- uses: redzynix/west-update@v1
    # Args used for west update, leave blank for none.
    # By default '--narrow --fetch-opt=--filter=tree:0' will be used
    args: ''

    # Directory where west update will be run, leave blank for current directory.
    # By default '.' will be used
    directory: ''

    # Tell action to initialize the project before updating.
    # If set to true action will run 'west init -l .' in provided directory
    init: true

    # Number of retries for west update, by default there are 3 retries.
    retries: 3
```

Author: Mateusz Redzynia <mredzynia@gmail.com>
