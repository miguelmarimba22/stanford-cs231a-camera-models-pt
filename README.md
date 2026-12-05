# Notas de Aula CS231A (Stanford) — Modelos de Câmera 📷

Tradução completa para o português brasileiro das notas de aula **CS231A Course Notes 1: Camera Models**, originalmente escritas por **Kenji Hata** e **Silvio Savarese** para a disciplina *CS231A: Computer Vision, From 3D Reconstruction to Recognition* da Universidade de Stanford.

O material foi formatado em $\LaTeX$ preservando todas as equações matemáticas, derivações matriciais, apêndices e descrições detalhadas das figuras originais.

## Conteúdo do Documento

O arquivo `notas_aula_cs231a_modelos_camera.tex` está estruturado nas seguintes seções:

1. **Introdução:** O papel da câmera na Visão Computacional.

2. **Câmeras Pinhole (Câmera Escura com Orifício):** Modelagem geométrica básica, plano retinal, distância focal, triângulos semelhantes e o compromisso entre nitidez e luminosidade.

3. **Câmeras e Lentes:** Modelo de refração paraxial (lente delgada), ponto focal, profundidade de campo e aberrações ópticas (distorção radial em almofada e em barril).

4. **Indo para o Espaço da Imagem Digital:**

   * O Modelo da Matriz da Câmera ($K$) e Coordenadas Homogêneas;

   * Parâmetros Intrínsecos (distância focal, deslocamento do centro óptico e inclinação/*skewness*);

   * Parâmetros Extrínsecos (matriz de rotação $R$ e vetor de translação $T$).

5. **Calibração de Câmera:** Estimativa de parâmetros via sistema linear sobredeterminado, Decomposição em Valores Singulares (SVD), recuperação de parâmetros intrínsecos/extrínsecos e configurações degeneradas.

6. **Tratando Distorções na Calibração de Câmera:** Introdução à modelagem de distorção radial isotrópica.

7. **Apêndice A — Transformações Rígidas:** Matrizes de rotação 3D, ângulos de Euler (*gimbal lock*), translação, escala e transformações afins vs. projetivas.

8. **Apêndice B — Diferentes Modelos de Câmera:** Modelo de perspectiva fraca (*weak perspective*) e modelo de projeção ortográfica.

## Como Compilar o Arquivo `.tex`

O documento utiliza o pacote `fontspec` e a fonte `Noto Sans` para suporte completo a caracteres em português. Por conta disso, recomenda-se compilar o arquivo utilizando **XeLaTeX** ou **LuaLaTeX**.

### Opção 1: Via Linha de Comando (Terminal)

Certifique-se de ter uma distribuição $\LaTeX$ instalada (como TeX Live ou MiKTeX) e execute:

```
xelatex notas_aula_cs231a_modelos_camera.tex

```

*(Execute o comando duas vezes caso precise atualizar referências internas).*

## Créditos e Referências

* **Autores Originais:** Kenji Hata e Silvio Savarese (Stanford University — CS231A).

* **Referências Bibliográficas Citadas no Texto:**

  * Hartley, R., & Zisserman, A. *Multiple View Geometry in Computer Vision*.

  * Forsyth, D. A., & Ponce, J. *Computer Vision: A Modern Approach*.

## Licença

Este material é destinado exclusivamente a fins educacionais e de estudo acadêmico. Todos os direitos do conteúdo original pertencem aos seus respectivos autores e à Universidade de Stanford.