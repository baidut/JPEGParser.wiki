Welcome to the JPEGParser wiki!

Think file format as a kind of advance programming language.
编程语言，如C，java是程序描述语言，描述了一个可执行程序，通过编译器将编程语言书写的源程序转为可执行程序。
文件标准，也可以视为一种文件描述语言，如JPEG可以视为图片文件描述语言，它描述了一个图片的内容，通过解码器可以将JPEG格式文件转为图像显示。
JPEG标准也有词法和语法部分，因此可以尝试将编译的词法语法构建工具（lex&yacc）运用到JPEG解码框架中。区别是源程序文件是基于符号（ascii码）的，而JPEG是基于比特的，我们需要定义比特的正则表达式。

```
%{
#include "stdio.h"
%}
%%
// Start Of Frame markers, non-differential, Huffman coding
X'FFC0'             printf("SOF0    Baseline DCT\n");
X'FFC1'             printf("SOF1    Extended sequential DCT\n");
X'FFC2'             printf("SOF2    Progressive DCT\n");
X'FFC3'             printf("SOF3    Lossless (sequential)\n");
// Start Of Frame markers, differential, Huffman coding
X'FFC5'             printf("SOF5    Differential sequential DCT\n");
X'FFC6'             printf("SOF6    Differential progressive DCT\n");
X'FFC7'             printf("SOF7    Differential lossless (sequential) \n");
// Start Of Frame markers, non-differential, arithmetic coding
X'FFC8'             printf("JPG     Reserved for JPEG extensions\n");
X'FFC9'             printf("SOF9    Extended sequential DCT\n");
X'FFCA'             printf("SOF10   Progressive DCT\n");
X'FFCB'             printf("SOF11   Lossless (sequential)\n");
// Start Of Frame markers, differential, arithmetic coding
X'FFCD'             printf("SOF13   Differential sequential DCT\n");
X'FFCE'             printf("SOF14   Differential progressive DCT\n");
X'FFCF'             printf("SOF15   Differential lossless (sequential)\n");
// Huffman table specification
X'FFC4'             printf("DHT     Define Huffman table(s)\n");
// Arithmetic coding conditioning specification
X'FFCC'             printf("DAC     Define arithmetic coding conditioning(s)\n");
// Restart interval termination
// X'FFD0' through X'FFD7' RSTm* Restart with modulo 8 count “m”
// X'FFD0-FFD7' 
X'FFD[0-7]'         printf("RSTm*   Restart with modulo 8 count “m”\n");
// Other markers
X'FFD8'             printf("SOI*    Start of image\n");
X'FFD9'             printf("EOI*    End of image\n");
X'FFDA'             printf("SOS     Start of scan\n");
X'FFDB'             printf("DQT     Define quantization table(s)\n");
X'FFDC'             printf("DNL     Define number of lines\n");
X'FFDD'             printf("DRI     Define restart interval\n");
X'FFDE'             printf("DHP     Define hierarchical progression\n");
X'FFDF'             printf("EXP     Expand reference component(s)\n");
X'FFE[0-F]'         printf("APPn    Reserved for application segments\n");
X'FFF[0-D]'         printf("JPGn    Reserved for JPEG extensions\n");
X'FFFE'             printf("COM     Comment\n");
// Reserved markers
X'FF01'             printf("TEM*    For temporary private use in arithmetic coding\n");
X'FF[02-BF]'        printf("RES     Reserved\n");
// X'FF02' through X'FFBF'  X'FF([1-B][0-F]|0[2-F])' FF 为一个字节，可以按照字符处理 FF 0x02-0xBF
%%
```
X'FFC4' X说明后面引号包裹的是十六进制，这里第一个引号冗余？

对方便编写面向理解性的解析工具有意义，但对编写需要速度优化的解码器可能意义不大。