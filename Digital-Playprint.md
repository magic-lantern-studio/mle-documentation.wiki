The Digital Playprint is a runtime translation of a _Digital Workprint_. The Digital Playprint is consumed by a Runtime Player or engine on the target platform. Thus the playprint must be _mastered_ for a particular platform. 

## Table of Contents
* [Introduction](#introduction)
* [Operational Codes](#operational-codes)

## Introduction

This document describes an API for accessing digital playprints during runtime. It also identifies the tools used for creating and manipulating the Digital Playprint and the components from which the playprint is comprised of. 

## Operational Codes

The Digital Playprint is essentially a binary representation of the _Digital Workprint_. It consists of an instruction set used to recreate the workprint during runtime. The instruction set is documented in the following table: 

Instruction | Opcode (Hex) | Opcode (Decimal) | Description 
----------- | ------------ | ---------------- | -----------
**beginActorSet** | 0x80 | 128 | _Deprecated_. Sets are specified through _Role_ bindings. 
**createActor** | 0x81 | 129 | Create an _Actor_. 
**setSet** | 0x82 | 130 | Define the active _Set_. 
**bindRole** | 0x83 | 131 | Bind a _Role_ to a _Set_. If necessary, the _Set_ will be created at this time. 
**parentRole** | 0x84 | 132 | Identify the parent for the current _Role_. 
**childRole** | 0x85  | 133 | Identify a child for the current _Role_. 
**setPropertyOffset** | 0x86 | 134 | Set the property offset for the current _Actor_ or _Set_. 
**setPropertyLength** | 0x87 | 135 | Set the length of the property for the current _Actor_ or _Set_. 
**copyProperty** | 0x88 | 136 | Copy the property into the current _Actor_ or _Set_. 
**copyMediaRef** | 0x89 | 137 | Copy the Media Reference into the current _Actor_ or _Set_
**endActorGroup** | 0x8a | 138 | Complete _Actor Group_ creation and initalization. 
**copyDynamicProperty** | 0x8b | 139 | Copy a dynamic property of variable length (i.e. string) into an _Actor_ or _Set_. 
**copyArrayProperty** | 0x8c | 140 | Copy an array of properties into an _Actor_ or _Set_. 
**createSet** | 0x8d | 141  | Create a _Set_. 
**endSet** | 0x8e  |142 | Complete _Set_ creation. 
