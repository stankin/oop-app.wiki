### Список тестов для функции `loadJson(file)` модуля загрузки:

* Вернуть result для файла с корректной структурой json

`it('should return result for valid json structure', function() {
    ...
}`

* Вернуть error для файла с содержимым, не соответствующим структуре json

`it('should return error for invalid json structure', function() {
    ...
}`

### Список тестов для функции `validateJson(json)` модуля валидации:

* Вернуть истину для файла, соответствующего спецификации

`it('should return true for valid json format', function() {
    ...
}`

* Вернуть ложь для файла, несоотвестиующего спецификации

`it('should return false for invalid json format', function() {
    ...
}`