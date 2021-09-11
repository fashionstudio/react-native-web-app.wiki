## Payment & Apple Pay

If your site has a payment system which needs access to Apple Pay, you need to use the `paymentPattern` prop.

|Name|Required|Default Value|Type|
|--|--|--|--|
|paymentPattern|false|sberbank.ru|`string` or `regex`|

This will only enable Apple Pay when the URL matches the `string` or `regex`.\
We can't keep Apple Pay always enabled because this wouldn't allow the app to communicate with the website by injecting JavaScript (needed for swipe to refresh)

## Custom font

The app shows some content when the user is offline.\
If your brand has its own font, use the [`expo-font`](https://www.npmjs.com/package/expo-font) library to load it, then pass its name.

|Name|Required|Default Value|Type|
|--|--|--|--|
|fontName|false|custom|`string`|

```tsx
const App = () => {
    let [fontsLoaded] = useFonts({
        myCustomFont: require("./assets/fonts/myfont.ttf"),
    });


    return (
       <WebApp fontName="myCustomFont" />
    );
}
```

## Push notifications

One reason you might want an app, is for its native features, such as push notifications.\
Of course, [PWAs](https://wikipedia.org/wiki/Progressive_web_application) have push notifications too, but their support on IOS is poor.

Thanks to the [expo-notifications](https://docs.expo.dev/versions/latest/sdk/notifications/) package, we can easily ask for notifications access on any device. 

### Request Token

Requesting the notification token is unbelievably simple.

Just pass the `requestNotificationPermission`.

|Name|Required|Default Value|Type|
|--|--|--|--|
|requestNotificationPermission|false|false|`boolean`|

**Usually you don't want to ask for permission immediately.**\
That's why we recommend setting a timeout of 1 / 1.5 minutes, after which you set the prop to `true`:

```tsx
const App = () => {
  const [requestNotif, setRequestNotif] = useState<boolean>(false);

  useEffect(() => {
    // Request Notifications after 1 minute
    setTimeout(() => setRequestNotif(true), 60 * 1000);
  }, [])

  return <WebApp requestNotificationPermission={requestNotif} />
}
```
---
### Get Token

Once you requested the token, you need to get it.
For this, use the `onPushRegistered` prop.

|Name|Required|Default Value|Type|
|--|--|--|--|
|onPushRegistered|false|empty function|[TOnPushRegistered](https://github.com/fashionstudio/react-native-web-app/blob/81a6cbdb4f8c32eda5a5ffb60e8060765163b547/src/types.ts#L5)|

Example: 

```tsx
<WebApp 
   requestNotificationPermission
   onPushRegistered={({ pushToken, error }) => {
     if (error)
       return console.error("Error while push registration:", error);

     console.log("new push token", pushToken)
   }}
/>
```
---
### How to use a Token

Expo has a complete documentation on how to use their tokens. [Read it here.](https://docs.expo.dev/push-notifications/sending-notifications/)

## Inject JS

Here is how to inject custom JS when the website is loading.

|Name|Required|Default Value|Type|
|--|--|--|--|
|customJSInjection|false|empty string|`string`|

Example:
```tsx
<WebApp customJSInjection={`
   alert("I'm alerting this from the website");
   document
```

## Custom Events