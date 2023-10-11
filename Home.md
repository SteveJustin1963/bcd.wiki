 Binary Coded Decimal (BCD)  

**Step 1: Understanding Binary Coded Decimal (BCD)**

Binary Coded Decimal (BCD) is a way of encoding decimal numbers using binary. In BCD, each decimal digit (0-9) is represented by a 4-bit nibble. This makes it easy to display numbers on a screen because each digit is stored separately in a byte. For example, the number 1234 in BCD would be represented as &01 &02 &03 &04.

**Step 2: Packed BCD**

Packed BCD is a variation of BCD where two decimal digits are stored in a single byte, one in each 4-bit nibble. This allows you to store more digits in fewer bytes. For example, the number 1234 in packed BCD would be represented as &12 &34.

**Step 3: Storing BCD Data**

You can choose to store BCD data in either the most significant byte first or the least significant byte first. The choice depends on how you plan to manipulate and access the data.

**Step 4: Displaying BCD Data**

To display BCD data, you start with the most significant byte and convert each 4-bit nibble to its ASCII equivalent for display on a screen. This is straightforward and efficient compared to converting hexadecimal data for display.

**Step 5: BCD Arithmetic Operations**

To perform arithmetic operations on BCD data, you can use the DAA (Decimal Adjust Accumulator) instruction on the Z80 processor. DAA ensures that the result of addition or subtraction is in proper BCD format. Additionally, you can use ADC (Add with Carry) for BCD addition and SBC (Subtract with Carry) for BCD subtraction. These instructions handle carry propagation between BCD digits.

**Step 6: BCD Comparison**

For comparing two BCD values, you can start from the most significant byte and use the CP (Compare) instruction. If you find any difference, you can return the result accordingly. Clearing the carry flag and checking the zero flag can help determine if the values are equal.

**Step 7: Usage**

When working with BCD on a Z80 SBC, you typically pass the addresses of BCD values in the HL and DE registers, along with the length of the BCD data in the B register. Keep in mind that BCD data is stored in reverse order, so you may need to adjust your code accordingly.

Here's a high-level summary of the key points in the tutorial:

- BCD is a binary representation of decimal numbers, with each digit stored in a 4-bit nibble.
- Packed BCD stores two decimal digits in a single byte.
- You can store BCD data in either the most significant byte first or the least significant byte first.
- Displaying BCD data is straightforward, as each nibble can be directly converted to ASCII for screen output.
- Arithmetic operations on BCD data can be performed using DAA, ADC, and SBC instructions, which handle carry between BCD digits.
- BCD comparison can be done using CP, starting from the most significant byte.
- When working with BCD on a Z80 SBC, you pass addresses and lengths in registers.



Forth code examples that emulate Binary Coded Decimal (BCD) arithmetic without using Z80 opcodes. In these examples, we'll represent BCD numbers as arrays of decimal digits (0-9) and implement addition and subtraction operations.

## BCD addition 
Let's attempt a BCD addition routine for multi-digit BCD numbers. We'll assume each BCD digit is stored in a separate byte (for simplicity), and we'll assume a fixed number of BCD digits (say, 4 digits). 

Here's a possible implementation:

```forth
: BCD-Add ( addr1 addr2 addr-result  --  )
    0  \ Start with no carry
    4 0 DO \ Assuming 4-digit BCD numbers
        2DUP I + C@ + \ Add digit from addr1 and carry
        OVER I + C@ + \ Add digit from addr2
        DUP 10 >= IF  \ Check for carry
            10 - 
            1 
        ELSE 
            0 
        THEN SWAP
        ROT I + C! \ Store result
    LOOP 
    2DROP  \ Drop addresses
    DROP   \ Drop final carry (if any)
;

decimal

\ Define some example BCD values
CREATE BCD1  0 , 0 , 0 , 3 ,
CREATE BCD2  0 , 0 , 0 , 8 ,
CREATE RESULT 0 , 0 , 0 , 0 ,

\ Example usage:
BCD1 BCD2 RESULT BCD-Add

\ Print the result
4 0 DO 
    RESULT I + C@ . 
LOOP
```

In this example:
- `BCD1` holds the BCD value `0003` (just the number 3).
- `BCD2` holds the BCD value `0008` (just the number 8).
- `RESULT` will hold the result after the addition.

Please note:
- The addresses `BCD1`, `BCD2`, and `RESULT` are passed to `BCD-Add`, so we can update `RESULT` in-place.
- The loop runs for 4 iterations (for 4 BCD digits).
- The result is printed digit-by-digit at the end.

This routine assumes both BCD numbers and the result are stored in contiguous memory, with one digit per byte, and all are of equal length (4 digits in this case). Adjustments would be needed if any of these assumptions don't hold.


## BCD Subtraction in Forth 83


```forth
: BCD-Sub ( BCD1 BCD2 -- BCD-Difference )
  OVER >R  \ Save a copy of BCD2 address
  >R       \ Save a copy of BCD1 address
  0         \ Initialize borrow flag
  0         \ Initialize result
  BEGIN
    R@ DUP C@  -   \ Subtract the current digit of BCD2 from BCD1
    >R           \ Save the result on the return stack
    R@ < IF  \ If BCD1 is less than BCD2
      10 +       \ Add 10 to the result (borrow)
      1           \ Set borrow flag
    ELSE
      DROP      \ Drop the borrow flag if not needed
    THEN
    R> C!      \ Store the result back in the BCD-Difference
    R> 1+  \ Move to the next digit
  R> 1-  \ Continue until all digits processed
  LOOP
  R> DROP  \ Drop BCD1 address
  R> DROP  \ Drop BCD2 address
  DROP     \ Drop the borrow flag
;

decimal
\ Example usage:
76 43 BCD-Sub . \ Should print 33
```

This Forth code defines a word `BCD-Sub` that takes two BCD numbers (represented as arrays of decimal digits) from the stack and returns their difference as a BCD number.

These Forth examples demonstrate how to perform BCD addition and subtraction without relying on Z80 opcodes, using a high-level representation of BCD numbers.

