
The new update system is based on the OpenELEC update backend. Big Thanks to them for providing us such great tools!!!

## Normal update check

1. Request
  * URL: `http://update.rasplex.com/update/updates.php`  
  * Arguments:
    * `i` the system/machine identifier (random id)
    * `d` the distribution. (`rasplex`)
    * `pa` the project and architecture (`RPi.arm`)
    * `v` the current system version (`<major>.<minor>.<patch>`)

1. Response:
```
{
  "data": {
    "update":"rasplex-RPi.arm-<major>.<minor>.<patch>.tar",
    "folder":"<folder>"
  }
}
```
1. Download-URL: `http://sourceforge.net/projects/rasplex/files/autoupdate/<folder>/<update>`


## Special requests

### Get the stable/bleeding release
It's also possible to determine the current stable or bleeding release using special update requests.
This can be achieved by using a special system identifier.

The following special system identifiers are supported:

| Identifier (`i`)               | result             |
|--------------------------------|--------------------|
| rasplex-update-check-stable    | returns update information to get the current stable release |
| rasplex-update-check-bleeding  | returns update information to get the current bleeding edge release |

The other parameters have to be set to the following values:
  * `d`: `rasplex`
  * `pa`: `RPi.arm`
  * `v`: the current system version or `0.0.0`

## Example
1. Request-URL: `http://update.rasplex.com/update/updates.php?i=rasplex-update-check-stable&d=rasplex&pa=RPi.arm&v=0.0.0`  
1. Response:
```
{
  "data": {
    "update":"rasplex-RPi.arm-0.3.0.tar",
    "folder":"rasplex"
  }
}
```
1. Download-URL: `http://sourceforge.net/projects/rasplex/files/autoupdate/rasplex/rasplex-RPi.arm-0.3.0.tar`
