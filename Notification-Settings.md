FOSSWarn allows you to select which event you would like to receive a notification for. For that, navigate to `settings -> notification settings`. 

<img width="432" height="409" alt="grafik" src="https://github.com/user-attachments/assets/56e54719-20c4-4749-a502-4c337b245bb6" />


FOSSWarn allows you to select a severity level as a global setting for every alert and event, and since version 1.1.0, also per alert category. 

## Global setting
<img width="443" height="161" alt="grafik" src="https://github.com/user-attachments/assets/2fa677e6-410d-4a26-85f7-1549685ca9b3" />

With the first slider, you define the global severity level at which you would like to receive a notification. The slider is inverted. By setting the slider to `moderate`, you will receive notifications for alerts with severities `extreme`, `severe`, and `moderate`, but you will not receive any notifications for `minor`. The global setting will always override the category settings. 


## Per-Category setting
<img width="432" height="815" alt="grafik" src="https://github.com/user-attachments/assets/169bb227-bad7-42e7-a59e-31f4096de4ef" />

Since version 1.1.0, you can also select the severity level for every alert category. Each warning can have one or more categories. Here, you can select the severity level at which you would like to receive notifications for each category. If one alert has multiple categories, the maximal setting is applied. The global setting will always override the category setting. You will notice that all sliders will move to the max allowed setting as soon as you move the global setting. 

### Example:
<img width="447" height="591" alt="grafik" src="https://github.com/user-attachments/assets/7ba1608c-15da-4bb3-8804-90f22634eeb0" />

You selected `minor` as a global setting, `extreme` for Environmental alerts, and `moderate` for weather. You will now receive notifications for the following alerts: 
```
- Category: Environmental
- Severity: extreme 
=> You will receive a notification
```

```
- Category: Environmental
- Severity: minor 
=> You will not receive a notification
```

```
- Category: Weather
- Severity: minor 
=> You will not receive a notification
```

```
- Category: Weather
- Severity: moderate 
=> You will receive a notification
```

```
- Category: Safety (or any other category)
- Severity: minor 
=> You will receive a notification
```
 
 





