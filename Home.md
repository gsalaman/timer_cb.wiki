# Usage summary

# ATMEGA 238 Timer register summary
To set up a periodic timer, you need to program the appropriate control registers to set up for CTC mode and select the appropriate prescaler.  

To calculate the periodicity, set the output compare register via the following math:  
`OCR = 16 MHz (clock) / prescaler / desired timer frequency`

## Example 1: Timer1 10ms timer
10 ms = 100 Hz    
OCR1A = 16,000,000 / 256 / 100 = 625    
TCCR1A = 0   
TCCR1B = B00001100   
TIMSK1 = B00000010   

## Example 2: Timer2 2ms timer
2 ms = 500 Hz  
OCR2A = 16,000,000 / 256 / 500 = 125  
TCCR2A = B00000010  
TCCR2B = B00000110  
TIMSK2 = B00000010  

# Timer1 Register Defines
Note this timer is shared with the servo library.
For full info, see the atmega 238 datasheet.
## TCCR1A
* Bits 7:4 - set to 0 for normal mode.
* Bit 1 - WGM 11
* Bit 0 - WGM 10

## TCCR1B
* Bit 4 - WGM 13
* Bit 3 - WGM 12
* Bits 2:0 - CS (clock scale) bits.  See table below 

## WGM for timer 1
set to 0100 (WGM 12 only) for CTC mode (clear on timer compare match)

## CS modes for timer1
* 000 = disable timer
* 001 = no clock prescaling
* 010 = 8 prescaling
* 011 = 64 prescaling
* 100 = 256 prescaling
* 101 = 1024 prescaling
* 11X used for external sources.

## TIMSK1
* bit 2: OCR1B ISR enable
* bit 1: OCR1A ISR enable
* bit 0: enable overflow ISR.

## OCR1A & OCR1B
Output control match registers.  For timer1, these are 16 bit...meaning a max of 65535.

# Timer2 Register defines
Note this timer is used by the tone() function.
For full info, see the atmega 238 datasheet.
## TCCR2A
* Bits 7:4 - set to 0 for normal mode.
* Bit 1 - WGM 21
* Bit 0 - WGM 20

## TCCR2B
* Bit 3 - WGM 22
* Bits 2:0 - CS (clock scale) bits.  See table below 

## WGM for timer 2
set to 010 (WGM 21 only) for CTC mode (clear on timer compare match)

## CS modes for timer 2
* 000 = disable timer
* 001 = no clock prescaling
* 010 = 8 prescaling
* 011 = 32 prescaling
* 100 = 64 prescaling
* 101 = 128 prescaling
* 110 = 256 prescaling
* 111 = 1024 prescaling

## TIMSK2
* bit 2: OCR2B ISR enable
* bit 1: OCR2A ISR enable
* bit 0: enable overflow ISR.

## OCR2A & OCR2B
Output control match registers.  For timer2, these are 8 bit...meaning a max of 255.
