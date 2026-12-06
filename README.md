@author: Jose Miguel Ruiz
"""

# Nombre del estudiante: Jose Miguel Ruiz Arias
# Grupo: 213022_280
# Programa: Ingeniería Industrial
# Código Fuente: autoría propia

# PROBLEMA 5: CALCULO DE HORAS SEMANALES

# 1. Crear la matriz con los datos de los trabajadores
matriz = [
    ["Trabajador 1", 8, 8, 8, 8, 8],
    ["Trabajador 2", 8, 8, 8, 8, 10],
    ["Trabajador 3", 7, 8, 8, 8, 7],
    ["Trabajador 4", 9, 9, 8, 8, 8]
]

# 2. Crear la funcion para calcular y clasificar las horas
def calcular_horas(trabajador):
    total = sum(trabajador[1:6])

    if total > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estandar"

    return total, clasificacion

# 3. Recorrer la matriz y mostrar los resultados
print("REPORTE DE HORAS SEMANALES")
print("----------------------------------------")

for trabajador in matriz:
    total, clasificacion = calcular_horas(trabajador)

    print("Trabajador:", trabajador[0])
    print("Total de horas:", total)
    print("Clasificacion:", clasificacion)
    print("----------------------------------------")
