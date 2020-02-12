Gets [Caverphone] phonetic of english text.

```javascript
english.caverphonePhonetic(txt, [ext]);
// txt: english text
// ext: extended Caverphone? (false)
```

```javascript
const english = require('extra-english');

english.caverphonePhonetic('Lee');
// 'L11111'

english.caverphonePhonetic('Lue');
// 'L11111'

english.caverphonePhonetic('Thompson', true);
// 'TMPSN'
```

[Caverphone]: https://en.wikipedia.org/wiki/Caverphone
