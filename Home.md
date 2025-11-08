# 🍔 CardápioOn — Aplicativo de Cardápio Digital e Gerenciamento de Pedidos

O **CardápioOn** é um aplicativo mobile desenvolvido em **React Native (Expo)** e integrado ao **Firebase**, voltado para **lanchonetes e restaurantes** que desejam digitalizar seus cardápios e gerenciar pedidos de forma simples e moderna.

O app oferece uma experiência intuitiva tanto para o **cliente**, que pode visualizar produtos, adicionar ao carrinho e finalizar o pedido, quanto para o **administrador**, que gerencia produtos e acompanha as solicitações em tempo real.

---

## 🚀 Funcionalidades Principais

### 👤 Usuário (Cliente)
- Cadastro e login de usuários.  
- Visualização de lanchonetes e cardápios disponíveis.  
- Adição de produtos ao carrinho com controle de quantidade.  
- Tela de checkout com resumo do pedido.  
- Finalização de pedido com confirmação visual.

### 🧑‍💼 Administrador
- Login administrativo seguro com controle de acesso.  
- Dashboard de gerenciamento de produtos.  
- Cadastro, edição e exclusão de produtos com imagem e preço.  
- Upload de imagens para o **Firebase Storage**.  
- Atualização automática em tempo real (**Realtime Database**).

---

## 🧩 Tecnologias Utilizadas
- ⚛️ **React Native (Expo)**
- 🔥 **Firebase Authentication**
- 💾 **Firebase Realtime Database**
- 🖼️ **Firebase Storage**
- 🧭 **React Navigation**
- 🛒 **Context API**
- 📷 **Expo Image Picker / Image Manipulator**

---

## 💡 Destaques Técnicos
- Upload de imagens com `getDownloadURL` e armazenamento otimizado.  
- Verificação de permissões administrativas no login.  
- Layout responsivo e otimizado para dispositivos Android.  
- Tratamento de erros robusto (com logs e placeholders).  
- Build standalone gerado via **EAS Build (Expo)** para distribuição Android.

---

## 🧱 Estrutura do Projeto
```bash
/src
 ├── screens
 │    ├── Home.js
 │    ├── LoginScreen.js
 │    ├── CadastroScreen.js
 │    ├── CarrinhoScreen.js
 │    ├── CheckoutScreen.js
 │    ├── AdminDashboard.js
 │    ├── AdminLoginScreen.js
 │    └── AdminProductForm.js
 │
 ├── contexts
 │    └── CarrinhoContext.js
 │
 ├── firebaseConfig.js
 └── App.js
