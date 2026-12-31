> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/sportwatch-how-to-use-battery/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to use Battery

This application provide you can learn how to use battery for Huawei Sport Watch models.

# Preview

<p style="align: left;">
  <img src='screenshots/battery1.png' width="24%"/>
  <img src='screenshots/battery2.png' width="24%"/>
</p>

# Use Cases

- Display battery level to the user
- Take specific actions depending on the battery level, such as not allowing some operations when device battery level
  is low.

# Tech Stack

- **Languages**: JS
- **Frameworks**: HarmonyOS SDK "4.0.0(10)"
- **Tools**: DevEco Studio Vers 5.1.0.842
- **Libraries**: @system.battery

# Directory Structure
```
 config.json
│
├───js
│   └───MainAbility
│       │   app.js
│       │
│       ├───i18n
│       │       en-US.json
│       │       zh-CN.json
│       │
│       └───pages
│           └───index
│                   index.css
│                   index.hml
│                   index.js
│
└───resources
    └───base
        ├───element
        │       string.json
        │
        └───media
                icon.png
                icon_small.png

```

# Constraints and Restrictions

## Supported Devices

- Huawei Sport (Lite) Watch GT 4/5/6
- Huawei Sport (Lite) GT4/5 Pro
- Huawei Sport (Lite) Fit 3/4
- Huawei Sport (Lite) D2
- Huawei Sport (Lite) Ultimate

# LICENSE

This app is distributed under the terms of the MIT License.
See the [LICENSE](/LICENSE) for more information.
