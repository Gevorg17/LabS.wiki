Функция для замены всех букв в строке на заглавные ******letterChange()****** принимает на вход один аргумент - указатель на строку.

``` haxe
char* letterChange(char* s)
{
	int len = strlen(s);
	for (int i = 0; i < len ; i++)
	{
			s[i] = toupper(s[i]);
	}
	return s;
} 