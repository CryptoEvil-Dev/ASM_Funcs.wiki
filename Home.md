Небольшие функции на NASM для C
Win64
Сборка:
     NASM> nasm -f win64 -o ASMfunc.obj
      GCC> gcc main.c ASMfunc.obj -o a.exe

void NASMWrite(char *message);
int NASMSize(char *text);

Write - Принимает указатель на строку. Можно передать не объявленную строку. Так: NASMWrite("Hello World!");
Size - Принимает так же указатель на строку. Можно передать не объявленную строку. Так: NASMSize("Hello World!");  - 12