# Zero Knowledge Terminology

## Claim

A claim (or statement) is an assertion that something is true. In the context of zero-Knowledge proofs (ZKPs). it referes tot he property being proven without revealing additional information.

It is the "claim" the prover is making about the "Witness"

Example of a Claim: I know a number x such that x is divisible by 12569323858, I am over the minimum age so that i can enter the club.

Summary: The claim is the thing that the prover is proving to the verifier without revealing any other additional information without revealing about what is that the prover knows.

## Private and Public Inputs

An input is a variable to our ZKP systems

### Private Inputs

Private imputs are inputs to the system which are only known to the prover and not the verifier

Example: I know a number x such that x^2 = 9. Here **x** is the private input (only known to the prover)

### Public Inputs

Inputs known to both the prover and the verifier. Used to check the proof's validity.

Example : "My age is over the minium age" so I can enter the club.
Private input => My age
Public Input => Minium age

## Constraints

Mathematical condition which must be satisfied in order for the claim to be valid

Constraints define the rules the inputs must follow. (R1CS,Plonk)

## Circuit

A system of constraints makes up the circuit
A series of mathematical relations and operations
The circuit defines how the constraints work together

## Witness

The set of private values that allow a prover to demonstrate that their claim or statement is valid/true

Include the private inputs but also can include intermediate calculations

The witness must satisfy the constraints of the circuit

## Prover

The prover is the entity that generates the proof of computauion to demonstrate knowledge of the witness while satisfying the circuit constraints.

## Verifier

The verifier is the entity that checks whether the proof is valid


## Trusted Setup

A trusted setup ceromony us a procedure that is done once to generate some data that must be used every time some cryptographic (ZK in this instance) protocol is run

Create a Secret => Transform the secret into cryptographic data => discard the secret => create the proofs using

### Trusted Setup Terminology

#### Toxic Waste

During trusted setup random values are generated if these values are leaked an attacker can forge invalid proofs that can pass verification

#### CRS (COMMON REFERENCE STRING)

A set of public parameters that both the prover and verifier use in the proof generation and verification processes.

#### SRS (STRUCTURED REFERENCE STRING)

A specific type of CRS data with a specific format (Uses the secret Toxic waste value τ (tau) )

#### MPC (MULTI PARTY COMPUTATION)

Each party contribute some random value to generate the secret τ and then they destory their part of the computation


#### The Powers of τ

Used specifically in Plonk and Groth16 (SNARKS)
Serices of Eleptic curve points created using MPC, its called the powers of τ beacuse each point on the Eleptic curve is created by some secret times the generated point

#### POLYNOMIAL COMMITMENT

P(x) = a0 + a1x + a2x^2 + ......... +adx^d

Powers of τ = {G,τG,τ^2G,....,τ^dG}

Commitment (hide cofficients)
C = a0G + a1(τG) + a2(τ^2G)+ .......+ ad(τ^dG)


## Trusted Setup Examples

### Circuit Specific

Example : Groth16
The cryptographic prameters need to be regenerated for every circuit

### Universal

Example: PLONK
The cryptographic parameters can be reused (for circuits upto a certain size)

## Phase 1 Powers of τ

Generates a general purpise SRS for curcuits of a certain size.

this step is not circuit specific and can be reused.

This is where the structured reference string (SRS) containg the encoded powers of τ as elecptic curve points is generated

These are the gτ, gτ^2, etc. elements

## Phase 2: Circuit Specific

The powers of tau are combined with the circuits constraints to produce an extended SRS (with its own toxic waste)

- This generates

1. A proving Key
2. A verification key

### Proof of Knowledge vs Proof of Computation

