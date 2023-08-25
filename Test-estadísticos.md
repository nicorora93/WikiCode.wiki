# Prueba de chi cuadrado (varios grupos)

a <- 33

b <- 29

c <- 31

d <- 40


a_n <- 368

b_n <- 317

c_n <- 288

d_n <- 337


matriz <- matrix(c(a, b, c, d,  a_n, b_n, c_n, d_n), ncol = 4, byrow = TRUE)

rownames(matriz) <- c("numerador", "denominador")

colnames(matriz) <- c("2019", "2020", "2021", "2022")


resultado <- chisq.test(matriz)

print(resultado)

