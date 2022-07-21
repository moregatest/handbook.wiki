## POS（詞性）
```
PERSON	People, including fictional.	人物
NORP	Nationalities or religious or political groups.	國家、宗教、政治團體
FAC	Buildings, airports, highways, bridges, etc.	建築、機場、高速公路、橋樑等
ORG	Companies, agencies, institutions, etc.	組織公司、機構等
GPE	Countries, cities, states.	國家、城市、州
LOC	Non-GPE locations, mountain ranges, bodies of water.	山脈、水體等
PRODUCT	Objects, vehicles, foods, etc. (Not services.)	車輛、食物等非服務性的產品
EVENT	Named hurricanes, battles, wars, sports events, etc.	颶風、戰爭、體育賽事等
WORK_OF_ART	Titles of books, songs, etc.	書名、歌名等
LAW	Named documents made into laws.	法律文書
LANGUAGE	Any named language.	語言
DATE	Absolute or relative dates or periods.	日期
TIME	Times smaller than a day.	小於1天的時間
PERCENT	Percentage, including “%”.	百分比
MONEY	Monetary values, including unit.	貨幣價值
QUANTITY	Measurements, as of weight or distance.	度量單位
ORDINAL	“first”, “second”, etc.	序數詞
CARDINAL	Numerals that do not fall under another type.	數量詞
ADJ:形容詞，例如大，舊，綠色，難以理解，第一個
ADP:位置，例如在期間
ADV:副詞，例如非常，明天，下來，哪裡，那裡
AUX:輔助，例如是，已經(完成)，將會(要做)，應該(要做)
CONJ:連詞，例如和，或，但
CCONJ:協調並列，例如和，或，但
DET:確定者，例如一個
INTJ:感嘆詞，例如psst，ouch，bravo，你好
NOUN:名詞，例如女孩，貓，樹，空氣，美女
NUM:數字，例如1，2017，一，七十七，IV，MMXIV
PART:粒子，例如不是
PRON:代詞，例如，我，你，他，她，自己，自己，某人
PROPN:專有名詞，例如瑪麗，約翰，倫敦，北約，HBO
PUNCT:標點符號，例如。，(，)，？
SCONJ:從屬連詞，例如如果，那麼，那
SYM:符號，例如$，％，§，©，+，−，×，÷，=，:)，oji
VERB:動詞，例如奔跑，奔跑，奔跑，吃，吃，吃
X:其他，例如sfpksdpsxmsa
SPACE:空格
```

## 詞形還原(Lemmatization)
```
import spacy
nlp = spacy.load("en_core_web_sm")
doc = nlp("The cat is on the table")
for token in doc:
print(f"{token.text} --- lemma: {token.lemma_}")

# The --- lemma: the
# cat --- lemma: cat
# is --- lemma: be
# on --- lemma: on
# the --- lemma: the
# table --- lemma: table
```

## 命名實體識別 (NER)
```
#命名實體識別是指在文本中標記命名的「真實世界」對象，例如人、公司或位置
import spacy
nlp = spacy.load("en_core_web_sm")
doc = nlp("Elon Musk cofounded the electronic-payment firm PayPal and formed SpaceX.")
for ent in doc.ents:
print(ent.text, ent.start_char, ent.end_char, ent.label_)

顯示的標籤有
PERSON:      People, including fictional.
NORP:        Nationalities or religious or political groups.
FAC:         Buildings, airports, highways, bridges, etc.
ORG:         Companies, agencies, institutions, etc.
GPE:         Countries, cities, states.
LOC:         Non-GPE locations, mountain ranges, bodies of water.
PRODUCT:     Objects, vehicles, foods, etc. (Not services.)
EVENT:       Named hurricanes, battles, wars, sports events, etc.
WORK_OF_ART: Titles of books, songs, etc.
LAW:         Named documents made into laws.
LANGUAGE:    Any named language.
DATE:        Absolute or relative dates or periods.
TIME:        Times smaller than a day.
PERCENT:     Percentage, including ”%“.
MONEY:       Monetary values, including unit.
QUANTITY:    Measurements, as of weight or distance.
ORDINAL:     “first”, “second”, etc.
CARDINAL:    Numerals that do not fall under another type.

# Elon Musk 0 9 PERSON
# PayPal 48 54 ORG
```

