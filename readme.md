# 📌 Low Code Dev – Plataforma de Perfis Profissionais (FlutterFlow + Supabase + Make)

Este projeto consiste no desenvolvimento de uma aplicação web simples utilizando uma plataforma FlutterFlow, integrada ao Supabase como banco de dados e autenticação, e ao Make, responsável por registrar automaticamente as interações dos usuários em uma planilha do Google Sheets.

A aplicação simula uma rede profissional voltada à conexão entre talentos e oportunidades.

## 👥 Integrantes do Grupo

**Nome:** `[Denise Shamira Chuquimia]` - **RM:** `[563714]`
**Nome:** `[Guilherme Naoki Hirayama]` - **RM:** `[563727]`
**Nome:** `[Thiago Alves Bassi Silva]` - **RM:** `[562304]`
**Nome:** `[Tandara Sartore Perez de Azevedo]` - **RM:** `[566455]`

## 🎯 Objetivo do Projeto

Criar uma aplicação interativa que apresente vagas de profissoes do futuro com foco em IA, permitindo que usuários vejam quais sao essas profissoes e saibam de detalhes.
A solução deve:

Apresentar profissoes com informações completas.

Consultar e registrar dados no Supabase.

Registrar interações (recomendações/mensagens) no Google Sheets via Make.

Ser responsiva, funcional e de fácil navegação.

## 🏗️ Arquitetura da Solução

A arquitetura da aplicação envolve três camadas principais:

Frontend (FlutterFlow)
Interface responsiva e intuitiva, que exibe lista de profissionais, busca, filtros e páginas de detalhes.

Backend (Supabase)

Banco de dados PostgreSQL.

Autenticação (email/senha).

API REST automática gerada pelo Supabase.

## 🚀 Como Executar o Projeto
✔️ 1. Acesse a aplicação publicada:

👉 https://gs-2-ii1582.flutterflow.app/listaProfissoes

✔️ 2. Banco de Dados

O banco já está hospedado no Supabase e configurado via chave API diretamente no FlutterFlow.