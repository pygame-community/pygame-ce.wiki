## What is SIMD?

**S**ingle **I**nstruction, **M**ultiple **D**ata. This is intended to contrast with the 'normal' programming paradigm (SISD - Single Instruction Single Data) where when you perform an operation between on one set of data at a time e.g.:

```C
result = 1 + 1
``` 
Your single instruction (here an addition operation) only added one pair of numbers together. In a SIMD paradigm you could imagine the operation working as in the pseudocode below:

```C
result = [1,2,3,4] + [1,2,3,4]
// result = [2,4,6,8]
```

where a single add operation works on all our individual pieces of data at the same time. To understand why this is useful and how we use this approach in Pygame CE I'm, going to take a quick swerve to talk about pixels.

## Pixels & Surfaces

In SDL (and most graphics libraries I'm familiar with) pixels have a format that describes how the pixel data is structured in memory. Generally the important questions answered by the pixel format is 'How much memory is this pixel going to use?', 'In what order are the colour channels?' and, to a lesser extent, 'Does this pixel have an alpha channel or not?'.

Most of our SIMD functions only operate on 32bit pixel data - this is partly because almost all pixel data in Pygame CE programs is 32bit so we get the biggest bang for our buck here, but also because the SIMD paradigm works best on this pixel format anyway because of how the available hardware instructions line up with the pixel colour channel data size.

In a 32bit pixel each colour channel gets 8bits of data devoted to it. If you are now struggling to recall the binary number system, or what computer memory looks like - 8 bits means you get 8 0s or 1s to work with for each channel:

```C
Red   = 1111 1111 // 255 red
Green = 0000 0000 // 0 green
Blue  = 0100 0000 // 64 blue
Alpha = 1100 1000 // 200 alpha
``` 

With Pygame CE surfaces we cannot be certain exactly which order our pixels will be in, sadly in the dawn of computing there was no agreement on the best ordering of pixel channels and now many orderings exist, so we have to carefully structure our operations on surfaces to be channel ordering aware when this matters. 

SDL (and thus Pygame's) Surface's 32bit pixels are stored in memory as a single block with each pixel's 32bits following directly after the pixel before it. If we were to represent the pixel above as hex and imagine 8 of identical colour in a surface, they might look like the below in memory:

```C
FF004014FF004014FF004014FF004014FF004014FF004014FF004014FF004014
//FF004014|FF004014|FF004014|FF004014|FF004014|FF004014|FF004014|FF004014
```


 

