This page explains how to set up your jupyter notebook environment at SNS. This only has to be done for once.

[Watch the tutorial video](https://www.youtube.com/watch?v=V-IA1_vF-90)

## Connect to SNS analysis cluster using thinlinc

SNS jupyter service is now only available from inside the SNS analysis cluseter. So the first step is
to connect to SNS analysis cluster using thinlinc.

1. Open http://analysis.sns.gov in a browser and log in
  ![analysis-login](https://cloud.githubusercontent.com/assets/1796155/19162491/1a31b038-8bc6-11e6-997f-d533c87ed79f.png)
2. Log in again if the screen saver was on 
  ![analysis-screensaver-login](https://cloud.githubusercontent.com/assets/1796155/19162488/1a2d68e8-8bc6-11e6-9019-cbc47d47ba85.png)

## Set up jupyter notebook environment
All the following steps happen inside the thinlinc window of the SNS analysis cluster.

1. Open a browser
  ![open-browser](https://cloud.githubusercontent.com/assets/1796155/19162492/1a33ae56-8bc6-11e6-932b-2be341adc597.png)
2. Browse to https://jupyter.sns.gov and log in
  ![jupyter-login](https://cloud.githubusercontent.com/assets/1796155/19162487/1a2d20d6-8bc6-11e6-8b40-097893dc69cd.png)
3. You are now presented the jupyter view of your home directory at analysis cluster as shown below. Click "notebooks" to open the "notebooks" directory. 
  ![browser](https://cloud.githubusercontent.com/assets/1796155/19820410/37a8dc8c-9d27-11e6-8f21-0fe7cb7d6729.png)
4. You are now in directory "notebooks". Click "CG1DImaging"
  ![contents of notebooks folder](https://cloud.githubusercontent.com/assets/1796155/19820734/a509bb4c-9d28-11e6-9dfb-79f2ab2852f5.png)
5. You are now in directory "CG1DImaging". Click "Welcome.ipynb"
  ![cg1dimaging-folder](https://cloud.githubusercontent.com/assets/1796155/22082692/bc8db36e-dd96-11e6-933b-cc4d893ee1f2.png)
6. In the "Welcome" notebook, click the cell that says

```
import sje
sje.setup(instrument="CG1DImaging")
```

  and type "shift-Enter" to execute it
  ![cg1dimaging-welcome](https://cloud.githubusercontent.com/assets/1796155/22084159/f34b697c-dd9c-11e6-9c07-461912c01d1a.png)
7. Close this notebook
  ![close-nb-for-sje-setup](https://cloud.githubusercontent.com/assets/1796155/19162489/1a2dda94-8bc6-11e6-85cc-f6d8ade78925.png)
8. It is done! Your SNS jupyter environment was set up. You are ready to move on to the next step. Use the jupyter notebooks for your data analysis.