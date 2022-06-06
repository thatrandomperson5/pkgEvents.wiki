Welcome to the pkgEvents wiki!
pkgEvents is a simple events package for making packages!
Basic Receiving:
```py
import package_name
#package trigger and get from pkg
event = package_name.event()
pkg = package_name()

@event.event
def event_name():
    print('event triggered')
```
