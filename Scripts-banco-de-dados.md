create table tbusuarios(
	iduser int primary key,
	usuario varchar(80)not null,
	fone varchar (15),
	login varchar(15)not null unique,
	senha varchar(15) not null
);

insert into tbusuarios(usuario,fone,login,senha)
values('ALberto Pinalli',98425-9487,'pinalli','1234');
insert into tbusuarios(iduser,usuario,fone,login,senha,perfil)
values(3,'Gamal Gama',934256787,'gama','1234','user');

--modificar dados
--update tbusuarios set fone = '9888-0808' where iduser = 1;
--update tbusuarios set perfil='admin' where iduser = 1;

--Adiciona coluna na tabela
alter table tbusuarios add column perfil varchar(20) not null;

--apaga um registro na tabela
delete from tbusuarios where iduser = 3;

create table tbclientes(
	idCli  int primary key auto_increment,
	nomeCli varchar(60) not null,
	endCli varchar(100),
	foneCli varchar(50) not null,
	emailCli varchar(50)
	);
	
insert into tbclientes(nomeCli,endCli,foneCli,emailCli)
	values('Valdemar Carvalho','Rua da cebola','9876-1234','val@email.com');

insert into tbclientes(nomeCli,endCli,foneCli,emailCli)
values('Carlos Barbos','Rua Guerra ','9098-5674','carl@email.com');
insert into tbclientes(idcli,nomecli,enderecocli,fonecli,emailcli)
	values('Valdemar Carvalho','Rua da cebola','9876-1234','val@email.com');
-------------------------------------------------------------------
create table tbos(
	os int primary key auto_increment,
	data_os timestamp default current_timestamp,
	equipamento varchar(150) not null,
	defeito varchar(200)not null,
	servico varchar (200),
	tecnico varchar (50),
	valor decimal(10,2),
	idcli int not null,
	foreign key (idcli) references tbclientes(idcli)
);
---------------------------------------------------------------
insert into tbos(equipamento,defeito,servico,tecnico, valor,idcli)
values ('Notebook','não liga','trocar fonte','Lucas', 234.00,1);

insert into tbos(equipamento,defeito,servico,tecnico, valor,idcli)
values ('Desktop','Tela azul','restaurar o sistema','Lourdes', 185.00,1);

---Inner Join das tabelas clientes e Os
select
O.os,equipamento,defeito,servico,valor,
C.nomecli,fonecli
from tbos as O
inner join tbclientes as C
on (O.idcli = C.idcli);
----------------------------------------------------------
-- adiciona um campo a tabela
alter table tbusuarios add column perfil varchar (20) not null;

-- remove um campo a tabela
alter table tbusuarios drope column perfil;

--remove um usuários da tabela
DELETE FROM tbusuarios WHERE iduser = 4;