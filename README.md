# QcomGeniSpi

Qualcomm GENI SPI controller operations. Callers provide register access and platform callbacks.

The 16K kebab trees pin this catalog component. `kebab-ios16-gpu` at `ac19788000534d6ae8686fbc83a27172eaa452cb` and `UniXNU-kebab` at `2974385b19ce72cf111a705e0105e86ac57e23ed` record [UniXNU/QcomGeniSpi](https://github.com/UniXNU/QcomGeniSpi) at `eac47baefe6a5d2368a70351e6ad1b6361bedbe2`. Those trees keep the pin in `components.toml`; the SPI sources themselves come from the catalog checkout.

Landed files are `GeniSpi.c`, `GeniSpi.h`, and `Test/geni-spi.c`, copied from that catalog pin. This snapshot matches the revision recorded by the 16K trees.

The catalog records `GeniSpi.c` as the source file and `NativeGeniSpi` as the runtime identifier. The 16K display script compiles `drivers/NativeGeniSpi/GeniSpi.c`. Host check:

```sh
cc -std=c11 -Wall -Wextra -Werror -O2 -o /tmp/geni-spi-test Test/geni-spi.c GeniSpi.c
/tmp/geni-spi-test
```

Build and interface details: [documentation](https://unixnu.com/drivers/qcom-geni-spi). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
