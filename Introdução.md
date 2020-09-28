# Executando o Projeto
* Primeiro verifique se a porta 3000 está liberada na sua máquina, caso não esteja, libere-a ou troque a porta no docker-compose.yml.
* Para iniciar o projeto, basta executar `docker-compose -d up`
* Na primeira vez que executar o projeto, também execute `docker-compose exec web rails db:seed` para gerar a conta de administrador.

# Executar Testes
* Utilize o comando `docker-compose run web rspec`

# Rotas
* `/` Página onde os usuários são capazes de realizar a reserva de um veículo
* `/admin` Área de administrador onde os operadores são capazes de criar, editar e remover veículos, reservas e outros administradores.

# Acesso de Administrador
* Execute `docker-compose exec web rails db:seed` caso ainda não tenha feito .
* Utilizar as credenciais abaixo para acessar o admin.
  * Usuário: admin@example.com
  * Senha: password