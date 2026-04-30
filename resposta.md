// 1. Criar e usar o banco de dados loja_virtual
use loja_virtual

// 3. Inserir um produto simples (Smartphone) usando insertOne()
db.produtos.insertOne({
  nome: "Smartphone Galaxy A15",
  categoria: "Eletronicos",
  preco: 1299.90,
  marca: "Samsung",
  armazenamento: "128GB",
  cor: "Azul"
})

// 4. Inserir pelo menos dois outros produtos de categorias diferentes usando insertMany()
db.produtos.insertMany([
  {
    nome: "MongoDB na Pratica",
    categoria: "Livros",
    preco: 79.90,
    autor: "Joao Silva",
    editora: "Tech Books",
    paginas: 320
  },
  {
    nome: "Camiseta Basica",
    categoria: "Roupas",
    preco: 49.90,
    tamanho: "M",
    cor: "Preta",
    material: "Algodao"
  },
  {
    nome: "Notebook Ultra X",
    categoria: "Eletronicos",
    preco: 3899.90,
    marca: "Lenovo",
    memoria_ram: "16GB",
    processador: "Intel i7"
  }
])

----------------------------------------------------------------------------------
// 1. Listar todos os produtos
db.produtos.find()

// 2. Buscar produtos com preco superior a 100
db.produtos.find({ preco: { $gt: 100 } })

// 3. Listar apenas produtos da categoria Eletronicos
db.produtos.find({ categoria: "Eletronicos" })

// 4. Retornar apenas nome e preco dos produtos
db.produtos.find({}, { nome: 1, preco: 1, _id: 0 })

---------------------------------------------------------------------------------

// 1. Atualizar o preco de um produto especifico (Ex: Smartphone)
db.produtos.updateOne(
  { nome: "Smartphone Galaxy A15" },
  { $set: { preco: 1199.00 } }
)

// 2. Adicionar o campo estoque para todos os produtos
db.produtos.updateMany(
  {},
  { $set: { estoque: 10 } }
)

// 3. Marcar produtos da categoria Roupas com promocao: true
db.produtos.updateMany(
  { categoria: "Roupas" },
  { $set: { promocao: true } }
)

----------------------------------------------------------------------------------
// 1. Remover um produto especifico
db.produtos.deleteOne({ nome: "Notebook Ultra X" })

// 2. Remover todos os produtos de uma categoria (Ex: Livros)
db.produtos.deleteMany({ categoria: "Livros" })