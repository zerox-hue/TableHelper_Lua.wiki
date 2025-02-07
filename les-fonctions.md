# Les fonctions
# Si une table contient une valeur
```LUA
local ContainValue = TableHelper.CheckContains(yourtab,value)
-- remplacer yourtab par votre table et value par votre valeur cette fonction retourne un bool ce qui fait que vous pouvez le stocker dans une variable comme dans cette exemple
```
# Supprimer une valeur d'une table
```LUA
TableHelper.DeleteAllWithValues(yourtab,value) -- Remplacez yourtab par votre table et value par votre valeur cette fonction sert à supprimer les valeurs d'une table
```
# Récupérer le première index d'une valeur
```Lua
local indexOfValue = TableHelper.GetFirstIndexOfValue(tab,value)
-- Cette fonction return l'index donc qui est un int
```
# Récupérer tous les indexs d'une valeur
```Lua
local TableAllIndex = GetAllIndexOfValue(tab,value)
-- Cette fonction return une table avec tous les indexs de la valeur
```
# Supprimer le premier index d'une valeur
```Lua
DeleteFirstWithValue(value,tab) -- Cette fonction supprime le premier index de votre valeur 
```