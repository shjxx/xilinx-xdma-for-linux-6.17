借鉴与AMD官方给出的XDMA驱动代码，经过部份改动可以在 linux 6.17.3-zen2-1-zen 内核下编译。
该内核的 bitfield.h 头文件需要经过部分改动，否则会报错，一些稳定版可能已经修复该bug。

(AI 真好用 （> o <）)

/*#define __unsigned_scalar_typeof(x) typeof(				\
		_Generic((x),						\
			char:	(unsigned char)0,			\
			__scalar_type_to_unsigned_cases(char),		\
			__scalar_type_to_unsigned_cases(short),		\
			__scalar_type_to_unsigned_cases(int),		\
			__scalar_type_to_unsigned_cases(long),		\
			__scalar_type_to_unsigned_cases(long long),	\
			default: (x)))
*/

#define __unsigned_scalar_typeof(x)                              \
    __typeof__(                                                  \
        __builtin_choose_expr(sizeof(x) <= sizeof(unsigned int), \
            (unsigned int)0,                                     \
        __builtin_choose_expr(sizeof(x) <= sizeof(unsigned long), \
            (unsigned long)0,                                    \
            (unsigned long long)0)))
