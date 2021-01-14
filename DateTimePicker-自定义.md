### 说明
`DateTimePicker` 主要由至多6个 `NumberPicker` 组成，所以在自定义布局时，根据自己所需的样式摆放 `NumberPicker` 即可。以下为注意事项
### 开始定制
* `DateTimePicker` 至多支持6个 `NumberPicker` ，你可以在xml中按需摆放1-6个 `NumberPicker`
* 为了让 `DateTimePicker` 找到 `NumberPicker` ，需要在xml中为 `NumberPicker` 指定 `id` 或 `tag`，规则如下
```kotlin
/**
 * year：np_datetime_year 
 * month：np_datetime_month
 * day：np_datetime_day 
 * hour：np_datetime_hour
 * minute：np_datetime_minute 
 * second：np_datetime_second 
 */
 android:id="@+id/np_datetime_year"  or  android:tag="np_datetime_year"
```
* 使用定制UI
> 在 [CardDatePickerDialog](https://github.com/loperSeven/DateTimePicker/wiki/CardDatePickerDialog-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E) 中使用
``` kotlin
fun setPickerLayout(@NotNull layoutResId: Int)
```
> 在 [DateTimePicker](https://github.com/loperSeven/DateTimePicker/wiki/DateTimePicker-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E) 中使用
``` xml
<com.loper7.date_time_picker.DateTimePicker
            android:id="@+id/dateTimePicker"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:layout="@layout/layout_date_picker_segmentation"
            />
```
或者
```kotlin
 dateTimePicker.setLayout(R.layout.layout_date_picker_segmentation)//自定义layout resId
```
### XML示例
* [segmentation](https://github.com/loperSeven/DateTimePicker/blob/master/app/src/main/res/layout/layout_date_picker_segmentation.xml)
* [pyramid](https://github.com/loperSeven/DateTimePicker/blob/master/app/src/main/res/layout/layout_date_picker_pyramid.xml)
* [grid](https://github.com/loperSeven/DateTimePicker/blob/master/app/src/main/res/layout/layout_date_picker_grid.xml)
### 示例图片
![](https://github.com/loperSeven/DateTimePicker/blob/master/images/mode_1.jpg)
![](https://github.com/loperSeven/DateTimePicker/blob/master/images/mode_2.jpg)
### 更高的拓展性
如果以上自定义并不能满足你的需求，你还可以定制你自己的 `DateTimePicker` , 可参照 [DateTimePicker.kt](https://github.com/loperSeven/DateTimePicker/blob/master/date_time_picker/src/main/java/com/loper7/date_time_picker/DateTimePicker.kt) 定义你想要属性以及在代码内编写你的UI逻辑。选择器的各种逻辑约束抽离在 [DateTimeController.kt](https://github.com/loperSeven/DateTimePicker/blob/master/date_time_picker/src/main/java/com/loper7/date_time_picker/common/DateTimeController.kt) ，你的 `DateTimePicker` 只需让 [DateTimeController.kt](https://github.com/loperSeven/DateTimePicker/blob/master/date_time_picker/src/main/java/com/loper7/date_time_picker/common/DateTimeController.kt) 绑定 `NumberPicker` 即可。比如：
```kotlin
DateTimeController().bindPicker(YEAR, mYearSpinner)
            .bindPicker(MONTH, mMonthSpinner)
            .bindPicker(DAY, mDaySpinner).bindPicker(HOUR, mHourSpinner)
            .bindPicker(MIN, mMinuteSpinner).bindPicker(SECOND, mSecondSpinner).build()
```
### 最后
快去定制你的 `DateTimePicker` 吧
