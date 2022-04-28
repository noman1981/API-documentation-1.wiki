API Reference
 Modules
Block.Header
This structure codifies the header of a block in the blockchain

EVM
Documentation for EVM

EVM.Address
EVM address functions and constants

EVM.Builtin
Implements the built-in functions as defined in Appendix E of the Yellow Paper. These are contract functions that natively exist in Ethereum

EVM.Debugger
A first-class debugger for the EVM. We are able to set breakpoints and walk through code execution

EVM.Debugger.Breakpoint
Breakpoints allow us to break execution of a given contract based on a set of conditions

EVM.Debugger.Command
Defines a command that can be run in the debugger

EVM.ExecEnv
Stores information about the execution environment which led to this EVM being called. This is, for instance, the sender of a payment or message to a contract, or a sub-contract call

EVM.Functions
Set of functions defined in the Yellow Paper that do not logically fit in other modules

EVM.Gas
Functions for interacting wth gas and costs of opscodes

EVM.Helpers
Various helper functions with no other home

EVM.Interface.Mock.MockAccountInterface
Simple implementation of an AccountInterface

EVM.Interface.Mock.MockBlockInterface
Simple implementation of a block interface that allows us to specify the given block headers

EVM.MachineCode
Functions for helping read a contract’s machine code

EVM.MachineState
Module for tracking the current machine state, which is roughly equivilant to the VM state for an executing contract

EVM.Memory
Functions to help us handle memory operations in the MachineState of the VM

EVM.Operation
Code to handle encoding and decoding operations from opcodes

EVM.Operation.BlockInformation
EVM.Operation.ComparisonAndBitwiseLogic
EVM.Operation.Duplication
EVM.Operation.EnvironmentalInformation
EVM.Operation.Exchange
EVM.Operation.Logging
EVM.Operation.Metadata
A simple struct to store metadata about all VM instructions

EVM.Operation.Metadata.BlockInformation
EVM.Operation.Metadata.ComparisonAndBitwiseLogic
EVM.Operation.Metadata.Duplication
EVM.Operation.Metadata.EnvironmentalInformation
EVM.Operation.Metadata.Exchange
EVM.Operation.Metadata.Logging
EVM.Operation.Metadata.Push
EVM.Operation.Metadata.SHA3
EVM.Operation.Metadata.StackMemoryStorageAndFlow
EVM.Operation.Metadata.StopAndArithmetic
EVM.Operation.Metadata.System
EVM.Operation.Push
EVM.Operation.Sha3
EVM.Operation.StackMemoryStorageAndFlow
EVM.Operation.StopAndArithmetic
EVM.Operation.System
EVM.ProgramCounter
Module for manipulating the program counter which keeps track of where we are in the contract code

EVM.Stack
Operations to read / write to the EVM’s stack

EVM.SubState
Functions for handling the sub-state that exists only between operations in an execution for a contract

EVM.VM
The core of the EVM which runs operations based on the opcodes of a contract during a transfer or message call

EVM.Wei
Functions for handling wei and conversions

MathHelper
Simple functions to help with common math functions

 Protocols
EVM.Interface.AccountInterface
Interface for interacting with accounts

EVM.Interface.BlockInterface
Interface for interacting with block headers