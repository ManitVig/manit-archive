---
title: Rapid Prototyping Process Chain
parent: Rapid Prototyping
nav_order: 2
---

# Rapid Prototyping Process Chain  
  
## Classification of RP Systems  
  

| Type | Material Form | Examples |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Liquid-Based | The initial form of material is in liquid state. Through a process known as curing the material is converted into solid form. | SLA, Solid Ground Curing (SGC), Teijin Seiki Soliform, CMET, SOUP, DLP, Polyjet |
| Solid-Based | The material is in the form of wire/filament, sheets, or pellets. | FDM, LOM, Multi-jet Modelling with wax, Paper Lamination Technology. |
| Powder-Based | The starting material is a fine powder. | SLS, 3DP, DSPC, MJS, EBM, DMLS, LENS |
  
## RP Process Chain  
As described previously, all RP processes a follow a basic structured approach. The general RP process chain involves 5 steps: 3D Modelling, data conversion and transmission, checking and preparing, building, and post-processing.  
  
### 3D Modelling  
A representative model of the part is created on a workstation using 3D CAD software, like solidworks, fusion 360, CATIA etc. It is usually the most time consuming part of RP. It is important that the 3D model is can be shared with the entire design team for stress analyses, FEM analysis, planning for manufacturing. This helps ensure that the model is feasible in all aspects.  
  
### Data Conversion and Transmission  
This conversion step is often the simplest and fastest step of the RP cycle. The prepared 3D model is first converted into the STL file format. The STL format originates from 3D system which pioneer the STeroeLithography system. The STL file format approximates the surfaces using tiny triangles. Curved surfaces require many such polygons and hence produce large files.   
  
The transmission step involves transferring of the prepared STL file from the design workstation to RP system’s computer. The RP system is a process or production machine, usually located on the shop floor. This transmission may be carried out using a diskette, email or Local Area Network (LAN).  
  
### Checking and Preparing (Pre-processing)  
STL files may contain errors. The errors may arise from mistakes in design or the conversion interface not being fool-proof. They may include gaps, missing facets, overlaps etc. These errors are identified with help of software and rectified using iteration.  
  
Once a model is verified to be error free, a specialised software is used to slice it into cross sections or layers.  
  
### Part Building  
A machine then takes the sliced information and builds the layers either through solidification of liquids, fusion of solids, or binding of powders. The layers are then bonded together to form the final 3D part. In most RP systems, this process is fully automated.  
  
### Post Processing  
The exact post processing required for a part depends on the building process used. It can involve cleaning of resin, brushing of powder, removal of excess material, support removal, post curing, surface finishing through sanding, polishing, painting etc.  
