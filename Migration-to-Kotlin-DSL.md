WIP

```
plugins {
    kotlin("multiplatform") version "1.3.50"
    id("org.hidetake.ssh") version "2.10.1"
}

repositories {
    mavenCentral()
    jcenter()
}

kotlin {
    linuxArm32Hfp {
        binaries {
            executable {
                entryPoint = "chifumi.robot.main"

                // libpigpio.so are compiled on raspberry pi and copied here
                linkerOpts = mutableListOf("-Lsrc/include/pigpio", "-lpigpio")

                // libPCA9685.so are compiled on raspberry pi and copied here
                linkerOpts = mutableListOf("-Lsrc/include/pca9685", "-lPCA9685")
            }
        }
        compilations.getByName("main") {
            val pigpio by cinterops.creating {
                includeDirs("src/include/pigpio")
            }
            val pca9685 by cinterops.creating {
                includeDirs("src/include/pca9685")
            }
        }
    }
}
```