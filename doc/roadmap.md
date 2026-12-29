# Roadmap

What each release contains is in the [changelog](../CHANGELOG.md); this page is about
what comes next.

## Planned

Mirrored from `hdmi-hal`: each item lands there first and here in the same release, with
the same shape. See `hdmi-hal`'s
[`doc/roadmap.md`](https://github.com/ashlar-display/hdmi-hal/blob/main/doc/roadmap.md)
for the details.

- **Further PHY configuration** — lane mapping, TMDS pre-emphasis and swing,
  spread-spectrum clocking and power states beyond off and on, each decided when the layer
  that needs it is built, in the traits or in a backend's own configuration (TMDS swing and
  pre-emphasis are the implementation's today, outside `TmdsPhy`). As trait methods with default implementations they are not
  breaking changes; as required methods they would be.
- **CEC traits** — message-level and bit-level, when CEC work begins.
