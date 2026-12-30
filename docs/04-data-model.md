# 04. Концептуальная модель данных

Это логическая модель, а не выбор конкретной СУБД или ORM.

## Сущности

### UserProfile
Профиль пользователя. Владелец личных запасов, цен, магазинов, календаря и партий.

### Ingredient
Канонический ингредиент: id, canonical_name, category, synonyms, calories_per_100g (nullable). Синонимы — альтернативные названия того же продукта.

### IngredientMeasure
Коэффициент пересчёта для конкретного ингредиента: ingredient_id, from_unit, to_unit, factor, is_approximate, note. Коэффициент может отсутствовать.

### UserIngredientData
Личные данные: profile_id, ingredient_id, is_available, quantity (nullable), unit (nullable). Без quantity флажок наличия не даёт права вычитать точный объём.

### UserProductOffer
Личная цена/упаковка/бренд/магазин: profile_id, ingredient_id, brand, store, package_quantity, package_unit, package_price, currency, observed_at. Необязательна для раннего MVP.

### Recipe
Постоянное описание: owner_profile_id, title, description, source_url, source_text, image_ref, base_servings (nullable), prep_time_minutes (nullable), rating, timestamps.

### RecipeIngredient
Строка исходного состава: recipe_id, ingredient_id (nullable для неразобранного элемента), quantity (nullable), unit, original_measure_text, preparation_note, is_optional, group_name, sort_order.

### RecipeInstruction
Шаг: recipe_id, step_number, text, time_minutes (nullable), temperature_value/unit (nullable), group_name.

### MealPlanEntry
Календарный слот: profile_id, recipe_id, date, meal_slot, planned_servings, cooking_batch_id (nullable), status.

### CookingBatch
Одно приготовление: profile_id, recipe_id, status (planned/prepared/cancelled), planned_servings, actual_servings (nullable), prepared_at, notes, timestamps.

### CookingBatchIngredient
Состав партии и snapshot после приготовления: batch_id, source_recipe_ingredient_id, original_ingredient_id, actual_ingredient_id, planned_quantity, actual_quantity, unit, is_substitution, is_approximate, note.

### BatchServingAllocation
Распределение фактических порций: batch_id, meal_plan_entry_id (nullable), servings_allocated, allocation_status (planned/consumed/removed/leftover), consumed_at.

## Связи
- Ingredient 1:N RecipeIngredient.
- Recipe 1:N RecipeIngredient.
- Recipe 1:N MealPlanEntry.
- Recipe 1:N CookingBatch.
- CookingBatch 1:N CookingBatchIngredient.
- CookingBatch 1:N BatchServingAllocation.
- Профиль 1:N личные цены, запасы, календарные записи и партии.

## Ограничения
- Рецепт не хранит данные конкретного приготовления.
- Приём пищи — план календаря, а не факт приготовления.
- Партия не создаётся автоматически из совпадающих календарных записей.
- После статуса prepared состав партии независим от будущих изменений рецепта.
- Личные цены и запасы всегда привязаны к profile_id.
- Конкретную схему связей и нормализацию согласует разработчик.
