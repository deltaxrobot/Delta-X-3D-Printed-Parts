<h1 align="center">Delta X 1</h1>

<p align="center">
  3D printing files, CAD models and assembly instructions for the Delta X 1 robot by IMWI Technology.
</p>

<p align="center">
  <img src="assets/delta-x-1.png" width="360" alt="Delta X 1 robot with three articulated arms supporting a moving tool platform">
</p>

<p align="center">
  <strong><a href="Delta-X-1/BOM-Delta-X-1-EN.xlsx?raw=true">Bill of materials (Excel)</a></strong>
  &nbsp;·&nbsp;
  <strong><a href="Delta-X-1/Delta-X-1-Build-Guide-EN.pdf">Build guide (PDF)</a></strong>
  &nbsp;·&nbsp;
  <strong><a href="Delta-X-1/Delta-X-1-Build-Kit-EN.zip?raw=true">Complete build kit (ZIP)</a></strong>
</p>

## Build a Delta X 1

The English build guide covers the three-axis Basic Kit with a pen holder. The guide is a draft and the parts list has not been verified on a physical build.

1. **Plan your order.** [Browse the parts list](Delta-X-1/) for AliExpress links, sizes and estimated prices in USD. Use the Excel BOM to calculate how many packs to buy.
2. **Prepare the parts.** Unzip the build kit and open `START-HERE.txt`. The filenames in `02-Print` show how many copies to print. Use the STEP files in `03-Machine` to request machining quotes.
3. **Assemble and test.** Follow the illustrated guide for assembly and wiring. Read pages 11–14 before connecting power. The stock firmware begins homing as soon as the controller starts.

## CAD models and parts

| Files | Contents |
| --- | --- |
| [Delta X 1 assembly (STEP)](Delta%20X%201%20-%20v2.STEP) | Complete v2 mechanical assembly for checking dimensions and fit |
| [Robot parts](Delta-X-Robot/) | Individual STL models in their original assembly positions |
| [End effectors](Delta-X-End-Effectors/) | Pen holder, vacuum tool and gripper models |
| [Conveyor X](Conveyor-X/) · [Slider X](Slider-X/) · [Tripod base](TripodBase.stl) | Parts for optional accessories |

## 3D printing settings

Start with the original CreX V2 print settings below. Orient each part in your slicer before printing.

| Material | Layer height | Infill | Supports | Rafts |
| --- | --- | --- | --- | --- |
| Black and blue PLA | 0.2 mm | 30% | Enabled | Disabled |

## Resources

[Robot specifications](https://docs.deltaxrobot.com/reference/specifications/sp_x1/) · [Firmware](https://github.com/deltaxrobot/Delta-X-Firmware) · [Delta X Robotics](https://www.deltaxrobot.com/) · [Community](https://www.facebook.com/groups/DeltaXCommunity/)

## License

IMWI Technology shares the mechanical designs under [CC BY-NC-SA 4.0](LICENSE.md). You may share and adapt them for noncommercial use with attribution. If you distribute modified designs, indicate your changes and use the same license. Contact IMWI Technology for commercial use.
