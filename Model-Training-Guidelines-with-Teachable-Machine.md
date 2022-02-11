For consistency across our trained models, please follow the guidelines below!

# [Teachable Machine](https://teachablemachine.withgoogle.com/) - Pose Project
## Setup Model
1. Go to the [Pose Project](https://teachablemachine.withgoogle.com/train/pose) page.
2. Edit _Class 1_ to _target_

> ![image](https://user-images.githubusercontent.com/42985918/153485934-1f96d8c5-59e5-4b45-95c4-6ee7a2be4054.png)

3. Add more classes to capture possible user poses which are NOT the target pose. (e.g. idle, armsUp, armsDown, bendOver, ...)

> ![image](https://user-images.githubusercontent.com/42985918/153485987-77934ef6-a75f-452b-bbf2-901b37ec9bf7.png)
> ![image](https://user-images.githubusercontent.com/42985918/153493849-70313c14-2a40-4f87-9e0c-ee9098dcfc0e.png)

## Data Collection
4. For data collection, click on _Webcam_.
5. Click on the settings icon and set it to _FPS: 24, Hold to Record: off, Delay: 5 seconds, Duration: 10 seconds_, and click _Save Settings_.

> ![image](https://user-images.githubusercontent.com/42985918/153486784-f229f3b2-e64d-4951-a165-584e0055832a.png)

6. Click on _Record 10 Seconds_, and set yourself within 5 seconds (the delay time) to record your pose data for 10 seconds (the duration time). Ideally fit your **entire body** (head to toe) into the **center** of the camera. Moving around a little can help to add some variance to the model, making the model perform better for different user input.

> ![image](https://user-images.githubusercontent.com/42985918/153487055-7478afa7-4756-4e76-8584-c629b4e70034.png)
> ![image](https://user-images.githubusercontent.com/42985918/153493705-1ce39b06-b897-4e0e-9107-66b02ac3e8d5.png)
> ![image](https://user-images.githubusercontent.com/42985918/153493757-9b96d907-d863-4f1d-bd5e-fe7c9da27105.png)

## Train Model
7. Once data collection is complete, click on _Train Model_ with its default settings. Make sure to not change browser tabs in order to complete the training process.

> ![image](https://user-images.githubusercontent.com/42985918/153490848-212413fe-a9ea-4019-ba45-1b458dac8b5c.png)

8. Once training is complete, you can test out your model realtime and see model predictions on the right.

> ![image](https://user-images.githubusercontent.com/42985918/153493564-33ebeeb0-255b-4876-81ec-7beeae3ac111.png)

## Export Model
9. Click on _Export Model_, then _Upload my model_ to generate a URL link for your custom trained model.

> ![image](https://user-images.githubusercontent.com/42985918/153491259-fe6b4c8f-6847-4f54-83af-82d8f4fc987b.png)

> ![image](https://user-images.githubusercontent.com/42985918/153492674-4a75c059-3505-41a6-b3d2-a17e260b5c68.png)

10. Copy the generated URL link to the Firebase database along with your reference pose image.

> ![image](https://user-images.githubusercontent.com/42985918/153492863-ecca4e69-954e-4094-afc9-d73cfd7bab40.png)

## Download Model
11. Click on the menu tab to the top left, and click on _Download project as a file_.

> <img width="358" alt="image" src="https://user-images.githubusercontent.com/42985918/153535776-bfc502e0-fc9c-44bb-bb0c-d15ba6a76f07.png">
> <img width="360" alt="image" src="https://user-images.githubusercontent.com/42985918/153535765-d28d56c6-efb2-4dab-8de4-a9a36a9f8775.png">

12. Rename the downloaded file to your model's name (e.g. **letter_p.tm**).

13. You can load this model by clicking on _Open project from file_ and selecting the downloaded **.tm** file.

> <img width="354" alt="image" src="https://user-images.githubusercontent.com/42985918/153535893-51f49dba-4909-4c04-afb5-1e669d4b7794.png">

