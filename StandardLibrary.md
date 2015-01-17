## Math

:question: **Question:** Do we support constants?

This mostly reflects pre 1.5 java.lang.Math

***

Trig functions

    float sin(float x)
    float cos(float x)
    float tan(float x)
    float asin(float x)
    float acos(float x)
    float atan(float x)
    float atan2(float y, float x)

Exponentials/Powers

    float exp(float x)
    float log(float x)
    float pow(float base, float exponent)
    float sqrt(float x)
    float cbrt(float x)
    
Rounding

    float ceil(float x)
    float floor(float x)
    float round(float x)

Misc

    int min(int a, int b)
    float min(float a, float b)
    int max(int a, int b)
    float max(float a, float b)
    int abs(int z)
    float abs(float x)

:question: Do we need shift and other bitwise operators? One could potentially use division/multiplication to emulate them, but there are subtleties with rounding and signs that might make it tricky.




