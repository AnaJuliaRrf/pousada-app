mkdir pousada-app
cd pousada-app
git init

# Criar README
cat > README.md <<'EOF'
# Pousada-App
Projeto exemplo para disciplina ISW-032 - Integração e Entrega Contínua.
EOF

# Configurar usuário
git config --global user.name "SeuNome"
git config --global user.email "seuemail@exemplo.com"

# Verificar status
git status