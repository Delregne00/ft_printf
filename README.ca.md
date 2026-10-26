# ft_printf

**Una reimplementació de la funció printf de C, amb els meus propis gestors de conversió.**

[English](README.md) · **Català** · [Español](README.es.md)

`Part del Common Core de 42 Barcelona` · `Rang 1` · `C` · `Variadic functions`

---

## Descripció

`ft_printf` reprodueix el comportament de `printf`: llegeix una cadena de format, troba cada conversió `%` i imprimeix l'argument corresponent. Retorna el nombre de caràcters escrits, com l'original.

## Què ensenya

- **Funcions variàdiques** amb `va_list`, `va_start`, `va_arg` i `va_end`.
- Convertir números a text en base 10 i base 16.
- Imprimir adreces de memòria (`%p`).
- Organitzar un projecte en mòduls amb una capçalera clara i una llibreria estàtica.

## Com funciona

El bucle principal recorre la cadena de format caràcter a caràcter. Els caràcters normals s'imprimeixen directament. Quan troba `%`, llegeix el caràcter següent i crida el gestor d'aquell tipus, que retorna quants caràcters ha imprès.

| Conversió | Imprimeix |
|:--:|:--|
| `%c` | un caràcter |
| `%s` | una cadena |
| `%p` | l'adreça d'un punter en hexadecimal |
| `%d` `%i` | un enter amb signe |
| `%u` | un enter sense signe |
| `%x` `%X` | hexadecimal, en minúscules o majúscules |
| `%%` | el signe de percentatge |

## Compilar i executar

```bash
git clone https://github.com/acarranz-dev/ft_printf.git
cd ft_printf
make            # builds libftprintf.a

cc main.c -L. -lftprintf -o program
```

## Estructura del projecte

```
ft_printf/
├── includes/ft_printf.h
├── src/
│   ├── ft_printf.c          # reads the format string and dispatches each conversion
│   ├── conversions/         # one file per type: char, str, int, uint, hex, pointer, percent
│   └── utils/               # itoa, uitoa, putchar, putstr, strlen, strdup
└── Makefile
```

---

[Més projectes al meu perfil](https://github.com/acarranz-dev)
