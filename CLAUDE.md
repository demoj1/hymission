# hymission — наш форк

Форк `gfhdhytghd/hymission` ради своего движка `layout_engine = "linear"`: строка = воркспейс,
окна слева направо в том порядке, в каком лежат на экране (сортировка по `natural.x`).
Используется в `~/Relink/hypr/hyprland.lua` (Caps+R).

## Remotes

- `origin` — апстрим `github.com/gfhdhytghd/hymission`, только fetch.
- `fork` — наш `github.com/demoj1/hymission`, сюда пушим master.
- Ветка `linear-backup-0.6` — версия до ребейза на 0.8.0, на случай отката.

Наши правки — коммиты `feat: linear layout engine` и `feat(linear): центрировать строки` поверх
`origin/master`, плюс `perf: анимация ... на 30% быстрее`: `OPEN_DURATION_MS`/`CLOSE_DURATION_MS`
в `overview_controller.cpp` 180/140 → 126/98 (в опции они не вынесены). Держать их отдельными
коммитами наверху, чтобы ребейз был тривиальным.

## Главная грабля: hyprpm update затирает linear

Если hyprpm смотрит на апстрим, `hyprpm update` молча пересобирает его поверх нашей сборки.
В апстриме `linear` нет, `parseLayoutEngine()` отдаёт `Grid`, и обзор раскладывает окна
не по экрану. Ошибок нет нигде, опция в `getoption` показывает `linear, set: true`.

Проверка, какой `.so` реально стоит:
```
strings /var/cache/hyprpm/dmr/hymission/hymission.so | grep -x linear   # пусто = апстрим
grep url /var/cache/hyprpm/dmr/state.toml                               # должен быть demoj1
```

hyprpm должен смотреть на форк:
```
hyprpm remove hymission
hyprpm add https://github.com/demoj1/hymission
hyprpm enable hymission
```

## Обновление после апдейта Hyprland

1. Плагин не грузится (ABI протух): просто `hyprpm update`, он пересоберёт форк.
2. Форк не собирается под новый Hyprland, а апстрим уже починил:
   ```
   git fetch origin && git rebase origin/master
   cmake --build build-ninja && (cd build-ninja && ctest)
   git push -f fork master && hyprpm update
   ```
3. Конфликт при ребейзе: правки только в `src/mission_layout.{hpp,cpp}` (enum,
   `computeLinearLayout()`), `src/overview_controller.cpp` (`parseLayoutEngine()`,
   `useWorkspaceRows`), `tools/layout_demo.cpp` (`--engine linear`).

## Сборка и проверка

- Только Ninja: в пути `~/:pet/` есть двоеточие, make на нём падает.
  `cmake -B build-ninja -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build-ninja`
- Тесты: `cd build-ninja && ctest`. Раскладка без композитора:
  `./build-ninja/hymission-layout-demo --engine linear --force-row-groups --stress 300`
  (`overlapArea`/`outOfBoundsArea` должны быть 0).
- Горячая подмена в живой сессии (29.09.2026 прошла без падения):
  ```
  cp build-ninja/libhymission.so /tmp/hymission-linear.so
  hyprctl plugin unload /var/cache/hyprpm/dmr/hymission/hymission.so
  hyprctl plugin load /tmp/hymission-linear.so && hyprctl reload
  ```
  Живёт до перезахода. `hyprpm reload` в живой сессии НЕ делать, дважды ронял композитор.
