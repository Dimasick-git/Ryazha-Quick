# Ryazha Quick · sys-quick

[**Скачать sys-quick.zip**](https://github.com/Dimasick-git/Ryazha-Quick/releases/latest/download/sys-quick.zip) · [Все версии](https://github.com/Dimasick-git/Ryazha-Quick/releases) · [Сообщить о проблеме](https://github.com/Dimasick-git/Ryazha-Quick/issues)

Удерживайте **HOME**, чтобы отрегулировать яркость и звук, включить режим полёта или открыть любимый оверлей поверх игры.

![Быстрое меню с шестью местами для оверлеев](media/overlays.jpg)

## Управление

| Действие | Как выполнить |
| --- | --- |
| Открыть панель | Удерживайте HOME |
| Добавить оверлей | Удерживайте оверлей в Ryzhand и перетащите его в свободную ячейку панели HOME |
| Изменить масштаб | Включите «Масштаб» в настройках консоли и дважды нажмите HOME |
| Настроить область | Перемещайте её стиком, меняйте увеличение кнопками X и Y или двумя пальцами на экране |
| Вернуться в игру с увеличением | Нажмите HOME один раз. Двойное нажатие отключает увеличение |

<details>
<summary>Яркость, звук и питание на Switch</summary>

![Нижняя часть панели с настройками и кнопками питания](media/power.jpg)

</details>

## Установка и обновление

1. Скачайте **sys-quick.zip** из [последнего релиза](https://github.com/Dimasick-git/Ryazha-Quick/releases/latest). Файл SHA256SUMS.txt позволяет проверить загрузку.
2. Сохраните копию прежнего `atmosphere/contents/010000000000100C/exefs.nsp`, если он есть. Распакуйте архив в корень microSD с объединением папок.
3. Перезагрузите консоль в Atmosphère и удерживайте HOME.

Для живого размытия используйте [Ryzhand Overlay 2.6.0](https://github.com/Dimasick-git/Ryazhahand-Overlay/releases/latest) и [nx-ovlloader 2.0.4-deko3d](https://github.com/Dimasick-git/nx-ovlloader/releases/latest).

Чтобы вернуть системную панель, уберите установленный файл `exefs.nsp` из папки `010000000000100C` и перезагрузитесь. Если ранее использовали другую панель, восстановите её из копии.

В этом репозитории размещены инструкция, снимки с консоли и готовые сборки. Для установки нужен архив **sys-quick.zip** в разделе Releases.

