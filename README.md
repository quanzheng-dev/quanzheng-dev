<p align="left"><img src="assets/profile-hero.svg" width="1200" alt="Hi, I'm Leo — Embedded Firmware Engineer. STM32, FreeRTOS, Bootloader and Embedded Networking."><br><img src="assets/technology-tags.svg" width="1200" alt="STM32, FreeRTOS, Bootloader planned, LVGL, lwIP, C, Keil and Git"></p>

<table>
<tr>
<td width="55%" valign="top">
<h3>👤 About Me</h3>
<p>Embedded firmware developer focused on MCU systems, RTOS integration and maintainable hardware/software boundaries.</p>
<p>I build practical firmware projects, debug peripheral interactions and develop reusable STM32 foundations.</p>
</td>
<td width="45%" valign="top">
<h3>🎯 Current Focus</h3>
<ul>
<li>STM32 firmware architecture</li>
<li>FreeRTOS-based embedded systems</li>
<li>Bootloader / IAP design <em>(planned)</em></li>
<li>Embedded networking with lwIP / Ethernet</li>
</ul>
</td>
</tr>
</table>

## ⚙️ Tech Stack <a href="https://github.com/quanzheng810-blip?tab=repositories"><img align="right" src="assets/view-repositories.svg" width="145" alt="View all repositories"></a>

<table>
<tr>
<td width="25%" valign="top"><strong>MCU</strong><p><code>STM32F103</code> <code>STM32F407</code><br><code>HC32L021</code></p></td>
<td width="25%" valign="top"><strong>Embedded</strong><p><code>C</code> <code>FreeRTOS</code> <code>LVGL</code><br><code>StdPeriph</code> <code>DMA</code> <code>Interrupts</code></p></td>
<td width="25%" valign="top"><strong>Interfaces &amp; Protocols</strong><p><code>UART</code> <code>I2C</code> <code>DCMI</code><br><code>Ethernet</code> <code>lwIP</code></p></td>
<td width="25%" valign="top"><strong>Tools</strong><p><code>Keil MDK</code> <code>Git</code><br><code>CMake</code> <sub>(host tests)</sub></p></td>
</tr>
</table>

## ⭐ Featured Projects <a href="https://github.com/quanzheng810-blip?tab=repositories"><img align="right" src="assets/view-repositories.svg" width="145" alt="View all repositories"></a>

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/quanzheng810-blip/stm32f407-template/tree/main/bootloader">STM32 Bootloader &amp; IAP</a> <img src="assets/status-planned.svg" width="63" alt="Planned"></h3>
<img align="right" src="assets/bootloader-project.svg" width="132" alt="Planned UART firmware update and Bootloader APP layout">
<p>Firmware update direction for STM32F407. The public repository currently contains a scaffold.</p>
<p><strong>Planned:</strong> transfer, validation, Flash programming and APP handoff.</p>
<p><code>STM32F407</code> <code>Bootloader</code> <code>UART IAP</code></p>
<p align="right"><a href="https://github.com/quanzheng810-blip/stm32f407-template/tree/main/bootloader">View public scaffold →</a></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/quanzheng810-blip/f407-camera-system">STM32F407 Camera System</a> <img src="assets/status-progress.svg" width="82" alt="In Progress"></h3>
<img align="right" src="assets/camera-adapter-preview.png" width="132" alt="Camera adapter assembly diagram from the real repository, not a hardware photo">
<p>OV5640 acquisition and LCD preview with integrated RTOS, UI and network foundations.</p>
<p><code>OV5640 → DCMI / DMA → LCD</code><br><sub>Network video transport is planned.</sub></p>
<p><code>STM32F407</code> <code>FreeRTOS</code> <code>LVGL</code> <code>lwIP</code> <code>Ethernet</code></p>
<p align="right"><a href="https://github.com/quanzheng810-blip/f407-camera-system">View repository →</a></p>
</td>
</tr>
<tr>
<td colspan="2" width="100%" valign="top">
<h3><a href="https://github.com/quanzheng810-blip/iPhone-ServiceTool">iPhone-ServiceTool</a> <img src="assets/status-early.svg" width="128" alt="Early Development"></h3>
<img align="right" src="assets/iphone-project.svg" width="132" alt="HC32L021 IDLE to SELECT state machine; execution is pending">
<p>HC32L021 device-control foundation with button debounce, LED timing and non-blocking state handling.</p>
<p><sub>Service actions and DFU / Recovery control are not implemented.</sub></p>
<p><code>HC32L021</code> <code>C</code> <code>State Machine</code></p>
<p align="right"><a href="https://github.com/quanzheng810-blip/iPhone-ServiceTool">View repository →</a></p>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
<h3>Engineering Focus</h3>
<ul>
<li>Clear module boundaries</li>
<li>Non-blocking firmware design</li>
<li>Reliability and recovery</li>
<li>Debuggability</li>
<li>Reusable MCU software architecture</li>
<li>Documentation alongside implementation</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>Current Engineering Direction</h3>
<ul>
<li>RTOS task and service coordination</li>
<li>Firmware update / Bootloader design</li>
<li>Embedded networking</li>
</ul>
</td>
</tr>
</table>

## Engineering Foundations

[**stm32f407-template**](https://github.com/quanzheng810-blip/stm32f407-template) — StdPeriph bare-metal baseline, HAL reference and firmware scaffolding.<br>
[**stm32f103-template**](https://github.com/quanzheng810-blip/stm32f103-template) — Bare-metal and FreeRTOS project foundations.

## Recommended Repositories

<table>
<tr>
<td width="50%" valign="top"><strong><a href="https://github.com/quanzheng810-blip/f407-camera-system">f407-camera-system</a></strong><br><sub>Camera acquisition, local display and network-stack integration.</sub></td>
<td width="50%" valign="top"><strong><a href="https://github.com/quanzheng810-blip/iPhone-ServiceTool">iPhone-ServiceTool</a></strong><br><sub>Early HC32L021 state-machine firmware foundation.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><strong><a href="https://github.com/quanzheng810-blip/stm32f407-template">stm32f407-template</a></strong><br><sub>Reusable STM32F407 bare-metal project foundations.</sub></td>
<td width="50%" valign="top"><strong><a href="https://github.com/quanzheng810-blip/stm32f103-template">stm32f103-template</a></strong><br><sub>STM32F103 bare-metal and FreeRTOS project foundations.</sub></td>
</tr>
</table>

<sub>A standalone Bootloader repository will take priority when its public implementation becomes available.</sub>
