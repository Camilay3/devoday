# Informativo

### Ordem padrão de codificação das rotas
```
Validators ➔ Routes ➔ Controllers ➔ Services ➔ Repositories ➔ Swagger
```

<br><br><br>

# Comandos
### Visualizar banco em tabelas
```shell
cd backend;
npx prisma studio
```

### Pull no banco
```shell
docker compose exec backend sh;
npx prisma db pull
```

### Reiniciar banco
```shell
docker compose down -v; # Apaga o banco
docker compose exec backend sh;
npx prisma migrate dev
```

### Migration
```shell
cd backend;
npx prisma migrate dev --name {descreva_a_alteracao}
```
