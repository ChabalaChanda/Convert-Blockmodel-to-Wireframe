Block Model to Wireframe

A Datamine automation script for converting a 3D block model into wireframe geometry.

<img width="417" height="212" alt="GUI" src="https://github.com/user-attachments/assets/6ce8d8b2-5cf3-463e-92a6-5356940a5f0c" />


Usage

Select Model: Browse and select the source Datamine block model.

Select Columns: Choose the block model attributes to include in the conversion.

Convert: Click the Convert button to generate the wireframe geometry.

Interface

<img width="336" height="205" alt="GUI_2" src="https://github.com/user-attachments/assets/b8721e34-ec0b-409a-ab0f-1b926e42d771" />

The tool provides a simple interface for selecting the model, selecting attributes, and converting.

Requirements

Datamine Studio with compatible scripting support.

A valid Datamine block model.

Required block geometry fields: XC, YC, ZC, XINC, YINC, ZINC.

Purpose

Simplifies the conversion of block model records into 3D wireframe geometry within Datamine, with the option to select additional model attributes.

Important

Look for the Field "UNRECID" which represents Unique Record ID for each block converted if you do not have uniquely defined IDs for your blocks.

Author: Chanda Chabala
Technology: JavaScript | HTML | Datamine COM/ActiveX
Contact: chabalachanda@yahoo.com
