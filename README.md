# ЛюдиИриски — Vue.js (ЛР №21)

Интерфейс мобильного приложения мониторинга нарушений охраны труда с ИИ: компоненты, директивы и события Vue.

## Требования
- Node.js 18+
- npm

## Запуск
```bash
git clone <ссылка-на-репозиторий>
cd lyudi-iriski-vue
npm install
npm run dev
```
Открыть http://localhost:5173

## Компоненты (src/components)
- `FilterInput.vue` — поле поиска, v-model (`modelValue` + `update:modelValue`)
- `ViolationCard.vue` — карточка нарушения, v-if/v-else-if/v-else, событие `confirm`
- `ViolationList.vue` — список карточек, v-for с :key

Родительский `App.vue` хранит данные, фильтрует список через computed и принимает события.

## Технологии
Vue 3 (Options API), Vite, scoped CSS.
