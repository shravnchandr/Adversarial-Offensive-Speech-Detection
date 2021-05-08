# Adversarial-Offensive-Speech-Detection
Improving Offensive Speech Detection using Adversarial Training!

all included - all the combinations were assigned a number and the model was trained on that

changes to dataset - 
   * every alternate word replaced with its synonyms
   * every other alternate word was gone through a random character deletion
   * emojis converted to its meaning
   * any non-alphabet character removed
   * stopwords removed
   * all the sentences in lower case


Latest Update - 
  Variations of data while training and validating -
    * mu - modified/adversarial training data & unmodified/original testing data
    * um - unmodified/original training data & modified/adversarial testing data
