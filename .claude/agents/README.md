# Agentes de revisión para Claude Code

Cinco revisores tomados de [affaan-m/ECC](https://github.com/affaan-m/ECC) (v2.2.3, commit `4adeee6`, 27-11-2026), carpeta `agents/`.

| Agente | Revisa |
|---|---|
| `csharp-reviewer` | Servidor .NET (`dotnet/`) |
| `vue-reviewer` | PWA de Sala y Cocina (`frontend/pwa`) |
| `database-reviewer` | PostgreSQL: consultas, índices, migraciones (lo de Supabase/RLS no aplica) |
| `python-reviewer` | Módulo puente de Odoo, si se hace |
| `security-reviewer` | Seguridad general |

Uso: solo bajo petición, por ejemplo «revisa con csharp-reviewer los cambios de esta rama».

## Cambios respecto al original

- Se quitó «MUST BE USED» / «Use PROACTIVELY» de las descripciones: no se lanzan solos.
- Se añadió la sección «Costiña project rules» que obliga a leer `AGENTS.md` y prioriza sus reglas.
- No se instaló nada más de ECC (ni hooks, ni skills, ni comandos, ni MCP).
- Las referencias a skills de ECC (`dotnet-patterns`, `postgres-patterns`…) no existen aquí; se ignoran.

## Licencia del original

```
MIT License

Copyright (c) 2026 Affaan Mustafa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
