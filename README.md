# Jurrasic-Park2
Parque de diversões
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:240046,100:9D4EDD&height=220&section=header&text=Jurassic%20Park%20Database&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=35" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?color=9D4EDD&size=26&center=true&vCenter=true&width=750&lines=Sistema+Jurassic+Park;Gerenciamento+de+Dinossauros;Banco+de+Dados+Temático" />
</p>

---

## 🦖 Sobre o Projeto

Este projeto é um sistema de **Banco de Dados inspirado em Jurassic Park**, com o objetivo de gerenciar informações sobre dinossauros, habitats e operações do parque.

A proposta une criatividade com conceitos técnicos de modelagem e manipulação de dados.

---

## 🎯 Objetivos

| Objetivo | Descrição |
|--------|----------|
| 🗄️ Organização | Estruturar dados do parque |
| 🧬 Controle | Gerenciar espécies de dinossauros |
| 🌿 Ambiente | Registrar habitats |
| 🔍 Consulta | Buscar informações rapidamente |

---

## 🛠️ Tecnologias Utilizadas

<p align="center">
  <img src="https://skillicons.dev/icons?i=mysql,sqlite&theme=dark" />
</p>

---

## 🧩 Estrutura do Banco

### 📊 Tabelas principais

- 🦕 **Dinossauros**
- 🌿 **Habitats**
- 👨‍🔬 **Pesquisadores**
- 🚪 **Recintos**
- 📋 **Controle do Parque**

---

## 📚 Exemplos de Dados

| Dinossauro | Tipo | Período | Habitat |
|-----------|------|--------|--------|
| T-Rex | Carnívoro | Cretáceo | Recinto A |
| Velociraptor | Carnívoro | Cretáceo | Recinto B |
| Triceratops | Herbívoro | Cretáceo | Recinto C |

---

## 💻 Comandos SQL Utilizados

```sql
CREATE TABLE dinossauros (
  id INT PRIMARY KEY,
  nome VARCHAR(50),
  tipo VARCHAR(20),
  periodo VARCHAR(30)
);

SELECT * FROM dinossauros;

INSERT INTO dinossauros VALUES (1, 'T-Rex', 'Carnívoro', 'Cretáceo');
