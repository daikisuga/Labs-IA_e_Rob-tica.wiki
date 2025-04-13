# Código
[Atv6 - VisaoComp](https://github.com/daikisuga/Labs-IA_e_Rob-tica/tree/96a265cf8a2d20b0981ceb5c431539e98f5cc2d7/Atv6%20-%20VisaoComp)  
[contornoFinal.py](https://github.com/daikisuga/Labs-IA_e_Rob-tica/blob/96a265cf8a2d20b0981ceb5c431539e98f5cc2d7/Atv6%20-%20VisaoComp/contorno.py)  

# Girafa

### Variáveis:
threshold = a/2+120  
tamanhoKernel = 10  

### Imagem:
![Figure_1](https://github.com/user-attachments/assets/9d84eceb-02ef-44d1-b60d-7db7647ed4ad)

# Avião

### Variáveis
threshold = a/2*1.1  
tamanhoKernel = 5  

### Imagem
![image](https://github.com/user-attachments/assets/1c2721b4-4bb3-457c-af6a-4e457ff45436)

# Satélite

### Variáveis
threshold = a/1.2  
tamanhoKernel = 1  
img_dilate = 10  

### Imagem
![image](https://github.com/user-attachments/assets/cc527629-ef37-45d1-86fe-a2c83420a424)

# Passo-a-passo
1. É a imagem normal.
2. A Imagem é passada para o grayscale e aplicado o blur, para facilitar o encontro das bordas.
3. A Imagem em preto e branco, com o blur removido.
4. As bordas da imagem.
5. As bordas da imagem com blur.
6. Realiza o Threshold na imagem.
7. Melhora a visualização da imagem.
8. Aplica a dilatação na imagem, removendo grande concentrações de ruídos.
9. Mostra a imagem final com as bordas encontradas.