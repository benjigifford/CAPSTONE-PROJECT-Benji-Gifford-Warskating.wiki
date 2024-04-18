This article is a tutorial for the hardware construction of the THRESHER device, plus how to get the OS up and running.

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/be7f2892-f9dc-4886-8aa3-76e862d95fc4)

We will go over:
- Imaging Raspberry Pi OS to a MicroSD card
- Setting proper configs for the monitor
- Hardware assembly

***

## Gathering Parts

Here's a list of parts I used for this project, with links for purchase.

- [Raspberry Pi 3B](https://r.search.yahoo.com/_ylt=AwrEb96YVCFmygQAWvJXNyoA;_ylu=Y29sbwNiZjEEcG9zAzEEdnRpZAMEc2VjA3Ny/RV=2/RE=1714669976/RO=10/RU=https%3a%2f%2fwww.raspberrypi.com%2fproducts%2fraspberry-pi-3-model-b-plus%2f/RK=2/RS=ISOuqkW2fViShfaXnY0dinrgFO0-)
- [ElecLab 7.4” LCD Touchscreen (1200x400)](https://www.amazon.com/ElecLab-Raspberry-Touchscreen-Capacitive-1280x400/dp/B09YJ37SBH/ref=asc_df_B09YJ37SBH?tag=bingshoppinga-20&linkCode=df0&hvadid=79920882151984&hvnetw=o&hvqmt=e&hvbmt=be&hvdev=c&hvlocint=&hvlocphy=&hvtargid=pla-4583520401452720&psc=1)
- [NEO-6M Ublox GPS Dongle](https://www.amazon.com/DWEII-GY-NEO6MV2-NEO6MV2-Control-Antenna/dp/B0BBM3MSJV/ref=sr_1_4?adgrpid=1339207551355912&dib=eyJ2IjoiMSJ9.wZ9gyz2L9D77FNNCoCeKRAEaV2UkCqYZ9M-2b9h3NwS9RJEkNvvoJzjCh_7kIrgYQ2ogYMaJlrxVare_PYrKVpOT6JCkFQ0OOy8k5tZgXnT5V_FkSR3jnrAxUqZti7iOORVrCuw8OBSBcIzOz2Nzuz2qyZ1WMqOGpWrdWBppvWFumMNEZGV69jLf8VLWywbzRvngw-S2pymVghumPD-yQXFUCqfIAB1j6CMrZLt1wvku93Fy3NMtiZL-68te1PgPl7j6-0MtPcIRKc_2mbOuceSD1m7d4wTBasSDi0Mv2aM.kyd9KJN3exivSenc4y3SnFfARv_ISAQbNxP9CnmO5OU&dib_tag=se&hvadid=83700733176603&hvbmt=be&hvdev=c&hvlocphy=67379&hvnetw=o&hvqmt=e&hvtargid=kwd-83701512285749%3Aloc-190&hydadcr=18826_13353392&keywords=neo%2Bgps%2B6m&qid=1713460513&sr=8-4&th=1)
- [Panda Wireless PAU09 Antenna](https://www.amazon.com/Panda-Wireless%C2%AE-Wireless-Adapter-Antennas/dp/B0B2QD6RPX/ref=sr_1_5?dib=eyJ2IjoiMSJ9.WvNj-tO6TZzQ54gCyYRYXSP0L414Gg1Z6Nr9FDkRWbaS0PnnJj3qzTXKxMRTx-5V_TCL8395j4Yltcve6UnONvdxLUdN61YjfPyFk3KK8SeCMDE2L5JMMtCUseNnxKFtCRNnjEXcNujVTX3zXzIuAJ5OfxHumxsjS4Y-IbYkITM.CK4ZsgAA8ZcZAyAUPRvb_k9qCeH2aMCekuzTRzqr0YY&dib_tag=se&m=A1K5RDMQ6V4659&marketplaceID=ATVPDKIKX0DER&qid=1713460599&redirect=true%3Ftag%3Dpandaw-20&s=merchant-items&sr=1-5)
- [Mini Bluetooth Keyboard](https://www.amazon.com/iPazzPort-Wireless-Handheld-Raspberry-KP-810-19S/dp/B01CE70TZC/ref=sr_1_6?crid=2AVZN33IVABOS&dib=eyJ2IjoiMSJ9.MXMLAOqlypZVDlg6RTgsG5gQbLNSRsC6xuDqP6dBOceIwZ3Zu8oPSTXKjbHQskWjcBfcalbX-NB-R81H0uBhQlLHxX9dHtbiQSMuU_xHracr8ABMxdEhtkPpUUi_5pdcimTEWqxEbwsdmQLMZZnj5IzTyGipUFF4gjr0xDRdEac47jbwyQHbOhtSSKUQXXKn31P0PpjPMcoyv4UnJl2hnaHVjrJr-XcroV8laTGv394.zajlGV63WaQp9LoYtY9N-s06EbzYTaatNeENEW6n7CQ&dib_tag=se&keywords=small+bluetooth+keyboard+for+raspberry+pi&qid=1713460672&sprefix=small+bluetooth+keyboard+for+raspberry+pi%2Caps%2C76&sr=8-6)

