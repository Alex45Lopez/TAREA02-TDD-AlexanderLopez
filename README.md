# TAREA02-TDD-AlexanderLopez

# test primero (Falla=)
def sin_duplicados(lista):
  pass # La función está vacía, por lo que el test fallará

test_list = [1, 2, 2, 3, 1]
expected_result = [1, 2, 3]
assert sin_duplicados(test_list) == expected_result, f"Test falló. Se esperaba {expected_result}, pero se obtuvo {sin_duplicados(test_list)}"

=== Code Execution Successful ===

-----------------------------------------------------------------------------------------------------------------------------------

# Codigo Minimo
def sin_duplicados(lista):
  vistos = set()
  resultado = []
  for elemento in lista:
    if elemento not in vistos:
      vistos.add(elemento)
      resultado.append(elemento)
  return resultado

  === Code Execution Successful ===

-------------------------------------------------------------------------------------------------------------------------------------

# test primero (exitoso)
def sin_duplicados(lista):
  vistos = set()
  resultado = []
  for elemento in lista:
    if elemento not in vistos:
      vistos.add(elemento)
      resultado.append(elemento)
  return resultado

test_list = [1, 2, 2, 3, 1]
expected_result = [1, 2, 3]

# Corriendo el test
result = sin_duplicados(test_list)
assert result == expected_result
print(f"✅ Test pasado! Para la lista {test_list}, el resultado es {result}, y se esperaba {expected_result}.")

# Otro test para el caso de lista vacía
assert sin_duplicados([]) == []
print("✅ Test para lista vacía pasado!")


✅ Test pasado! Para la lista [1, 2, 2, 3, 1], el resultado es [1, 2, 3], y se esperaba [1, 2, 3].
✅ Test para lista vacía pasado!

=== Code Execution Successful ===

------------------------------------------------------------------------------------------------------------------------
