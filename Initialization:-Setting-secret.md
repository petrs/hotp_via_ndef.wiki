## URL format
The card accepts secret in slightly modified Google Authenticator otpauth URL. (no counter or any parameter other than secret)

    otpauth://hotp/username@server/?secret=base32encodedsecret

> Please note that counter currently can't be set using URL, and restarted to 0 when the key is updated

Example: for [RFC 4226](https://tools.ietf.org/html/rfc4226#page-32) test secret `0x31 0x32 0x33 0x34 0x35 0x36 0x37 0x38 0x39 0x30 0x31 0x32 0x33 0x34 0x35 0x36 0x37 0x38 0x39 0x30` OTPAUTH URL would look like this:

    otpauth://hotp/crocs@muni.cz?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ

Note: account name (`crocs@muni.cz` in this example) is usually used in software generators to label added account. It is not used in OTP computation and is ignored by the card.

## Loading otpauth URL 

> Please make sure you have [[set payload|Initialization: Setting payload]] *before* setting secret, as every time card is being written on some card read operations are executed, causing generation of new OTP codes, which may result in desynchronization of counter on server and on card.

Procedure is similar to loading any other URL and is described on [[Setting payload|Initialization: Setting payload]] page and on following animation.

<a href="https://fi.muni.cz/~xzelina1/videos/?vid=keyWrite" target="_blank"><img src="https://fi.muni.cz/~xzelina1/videos/keyWrite.png" width="200"></a>

After these steps are finished, the card is ready to use.

<a href="https://fi.muni.cz/~xzelina1/videos/?vid=keyRead" target="_blank"><img src="https://fi.muni.cz/~xzelina1/videos/keyRead.png" width="200"></a>
