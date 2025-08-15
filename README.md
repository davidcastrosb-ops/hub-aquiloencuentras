# Hub AquiloEncuentras

Portada central para www.aquiloencuentras.com.mx con enlaces a subdominios:
- https://mascotas.aquiloencuentras.com.mx
- https://ambiara.aquiloencuentras.com.mx
- https://pasoseguro.aquiloencuentras.com.mx

## Publicación (GitHub + Vercel)
1) Crear repo, subir estos archivos (index.html, /assets, vercel.json).
2) Importar a Vercel (Framework: Other) y Deploy.
3) En **Project → Settings → Domains** añadir:
   - `www.aquiloencuentras.com.mx` (principal)
   - `aquiloencuentras.com.mx` (apex) y redirigir a www.

## DNS en GoDaddy
- `www` → **CNAME** hacia el valor que muestre Vercel (p.ej. un host `*.vercel-dns-xxx.com`).
- Dominio raíz `aquiloencuentras.com.mx` → **A** a `76.76.21.21` o el valor que sugiera Vercel para el apex.
