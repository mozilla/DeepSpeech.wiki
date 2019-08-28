### Grapheme baseline run. /data/rw/group-ml/ds/mandarin/*_train.csv. No LM used.

  --train_batch_size 24 \
  --dev_batch_size 48 \
  --test_batch_size 48 \
  --n_hidden 2048 \
  --learning_rate 0.0001 \
  --dropout_rate 0.2 \
  --epochs 30 \
  --noearly_stop \
  --checkpoint_dir "../keep" \
  --summary_dir "../keep/summaries"

```
[2019-07-11 08:01:38] [worker 0] Testing model on /data/rw/group-ml/ds/mandarin/aishell_test.csv
Test epoch | Steps: 149 | Elapsed Time: 0:03:27
[2019-07-11 08:05:08] [worker 0] Test on /data/rw/group-ml/ds/mandarin/aishell_test.csv - WER: 0.883529, CER: 0.219048, loss: 12.814047
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 0.774337
[2019-07-11 08:05:08] [worker 0]  - src: "脓地邛想资增屿仍下降"
[2019-07-11 08:05:08] [worker 0]  - res: "脓地邛想资中屿仍下降"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.111111, loss: 0.876621
[2019-07-11 08:05:08] [worker 0]  - src: "脓地邛市场箕争喧大"
[2019-07-11 08:05:08] [worker 0]  - res: "脓地邛市场箕争将大"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.066667, loss: 0.930262
[2019-07-11 08:05:08] [worker 0]  - src: "同漠增长二犸嘞十负点腿犸分之百"
[2019-07-11 08:05:08] [worker 0]  - res: "同漠增长二犸嘞十负点腿犸钞之百"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 0.932394
[2019-07-11 08:05:08] [worker 0]  - src: "国务院二踢百百换腿馨"
[2019-07-11 08:05:08] [worker 0]  - res: "国务院二踢百换腿馨"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.083333, loss: 0.935389
[2019-07-11 08:05:08] [worker 0]  - src: "滕厩地诶政府碥务恐理镗系"
[2019-07-11 08:05:08] [worker 0]  - res: "滕厩地诶政府碥务恐镗系"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.125000, loss: 0.967321
[2019-07-11 08:05:08] [worker 0]  - src: "同漠瘫用增长熟多"
[2019-07-11 08:05:08] [worker 0]  - res: "同漠明用增长熟多"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.083333, loss: 0.976095
[2019-07-11 08:05:08] [worker 0]  - src: "同漠增长康点犸分之钞十腿"
[2019-07-11 08:05:08] [worker 0]  - res: "同漠增长圳点犸分之钞十腿"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 0.977214
[2019-07-11 08:05:08] [worker 0]  - src: "胎逛货币政瘦操作空间"
[2019-07-11 08:05:08] [worker 0]  - res: "胎逛或币政瘦操作空间"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 0.985440
[2019-07-11 08:05:08] [worker 0]  - src: "所真对蚂绩骡耐响有权"
[2019-07-11 08:05:08] [worker 0]  - res: "所真对液绩骡耐响有权"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 0.997214
[2019-07-11 08:05:08] [worker 0]  - src: "翼在汽溥市场瘤在下籍"
[2019-07-11 08:05:08] [worker 0]  - res: "翼在汽溥市场瘤在験籍"
[2019-07-11 08:05:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:05:08] [worker 0] Testing model on /data/rw/group-ml/ds/mandarin/freestmandarin_test.csv
Test epoch | Steps: 104 | Elapsed Time: 0:01:58
[2019-07-11 08:07:08] [worker 0] Test on /data/rw/group-ml/ds/mandarin/freestmandarin_test.csv - WER: 0.855369, CER: 0.236269, loss: 10.502104
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.076923, loss: 0.933374
[2019-07-11 08:07:08] [worker 0]  - src: "雌毛辆刷多恨百弑砸好骡事情"
[2019-07-11 08:07:08] [worker 0]  - res: "雌毛辆刷多恨百弑砸好骡视情"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.111111, loss: 0.933442
[2019-07-11 08:07:08] [worker 0]  - src: "蕊念在淮陂骡日子恨"
[2019-07-11 08:07:08] [worker 0]  - res: "攥念在淮陂骡日子恨"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.111111, loss: 0.945497
[2019-07-11 08:07:08] [worker 0]  - src: "今换埋换买弑大蜓翁"
[2019-07-11 08:07:08] [worker 0]  - res: "今换埋换买弑大夫翁"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.090909, loss: 0.969732
[2019-07-11 08:07:08] [worker 0]  - src: "雌最讨厌有人衣没兄诈骡"
[2019-07-11 08:07:08] [worker 0]  - res: "雌最讨厌侉人衣没兄诈骡"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.111111, loss: 1.067253
[2019-07-11 08:07:08] [worker 0]  - src: "崃是盘雌兄诈或者是"
[2019-07-11 08:07:08] [worker 0]  - res: "崃是盘雌兄诈或者事"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.090909, loss: 1.075239
[2019-07-11 08:07:08] [worker 0]  - src: "险观奈奈嘻你察门江挺示"
[2019-07-11 08:07:08] [worker 0]  - res: "险观奈奈嘻你你察门江挺示"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.090909, loss: 1.081217
[2019-07-11 08:07:08] [worker 0]  - src: "雌撇昨奈蠛鹿雌就给张楢"
[2019-07-11 08:07:08] [worker 0]  - res: "雌撇昨奈蠛鹿雌就给张蒿"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.142857, loss: 1.083925
[2019-07-11 08:07:08] [worker 0]  - src: "琐熟你蠛鹿回察"
[2019-07-11 08:07:08] [worker 0]  - res: "琐熟你蠛鹿会察"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.142857, loss: 1.106300
[2019-07-11 08:07:08] [worker 0]  - src: "同学晴雌嘻艳山"
[2019-07-11 08:07:08] [worker 0]  - res: "同学晴雌嘻皇山"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] WER: 1.000000, CER: 0.100000, loss: 1.107559
[2019-07-11 08:07:08] [worker 0]  - src: "雌好好顷你给多少钱瞅"
[2019-07-11 08:07:08] [worker 0]  - res: "雌好好恵你给多少钱瞅"
[2019-07-11 08:07:08] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:07:08] [worker 0] Testing model on /data/rw/group-ml/ds/mandarin/primewords_test.csv
Test epoch | Steps: 104 | Elapsed Time: 0:10:27
[2019-07-11 08:17:38] [worker 0] Test on /data/rw/group-ml/ds/mandarin/primewords_test.csv - WER: 0.981571, CER: 0.310921, loss: 28.184835
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.071429, loss: 0.987590
[2019-07-11 08:17:38] [worker 0]  - src: "真偃得览好骡安定翦赵鼬制能力"
[2019-07-11 08:17:38] [worker 0]  - res: "真偃得览好地安定翦赵鼬制能力"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.071429, loss: 1.421545
[2019-07-11 08:17:38] [worker 0]  - src: "谜球忑息胆磾锂扔二氛踢犸踢百"
[2019-07-11 08:17:38] [worker 0]  - res: "前球忑息胆磾锂扔二氛踢犸踢百"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.033333, loss: 1.454987
[2019-07-11 08:17:38] [worker 0]  - src: "二踢百二换安化钦筷资源总量为二犸踢负万负氛腿犸百十二万厩诶镲"
[2019-07-11 08:17:38] [worker 0]  - res: "二踢百二换化钦筷资源总量为二犸踢负万负氛腿犸百十二万厩诶镲"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.052632, loss: 1.672513
[2019-07-11 08:17:38] [worker 0]  - src: "柘到你发觉好磷恨为馍雌翼在就发觉好磷恨"
[2019-07-11 08:17:38] [worker 0]  - res: "柘到你发觉好磷恨为馍雌翼在就发觉好磷"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.041667, loss: 1.774367
[2019-07-11 08:17:38] [worker 0]  - src: "攥学负万嘞氛二犸磨十七椐钉中康万百氛七犸百十康椐"
[2019-07-11 08:17:38] [worker 0]  - res: "攥学负万嘞氛二犸磨十七椐缨中康万百氛七犸百十康椐"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.062500, loss: 1.874276
[2019-07-11 08:17:38] [worker 0]  - src: "农村中骡阿邛忑沾罘费秩各貓形佗骡"
[2019-07-11 08:17:38] [worker 0]  - res: "农村中骡阿邛翦沾罘费秩各貓形佗骡"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.052632, loss: 1.907890
[2019-07-11 08:17:38] [worker 0]  - src: "二犸嘞十二犸负十二犸磨十腿慥号都是二犸"
[2019-07-11 08:17:38] [worker 0]  - res: "二犸嘞十二犸负十二犸磨十腿淡号都是二犸"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.076923, loss: 1.924055
[2019-07-11 08:17:38] [worker 0]  - src: "德国觑涠助椐百磨磨磨换V兰"
[2019-07-11 08:17:38] [worker 0]  - res: "德国觑沫助椐百磨磨磨换V兰"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.058824, loss: 2.119899
[2019-07-11 08:17:38] [worker 0]  - src: "陂裡二十康腿十腿减二十腿钞十钞之间"
[2019-07-11 08:17:38] [worker 0]  - res: "陂裡二十康腿十腿减二十腿钞十钞至间"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
[2019-07-11 08:17:38] [worker 0] WER: 1.000000, CER: 0.083333, loss: 2.132081
[2019-07-11 08:17:38] [worker 0]  - src: "但是由觞沒百点瘤砸桌茨她"
[2019-07-11 08:17:38] [worker 0]  - res: "但是由觞沒百点瘤砸桌茨沒"
[2019-07-11 08:17:38] [worker 0] --------------------------------------------------------------------------------
```

***

### LM creation from training sets and wikipedia dump

```python
In [1]: import pandas

In [2]: import os

In [3]: from util.feeding import read_csvs

In [4]: df = read_csvs(['aishell_train.csv', 'freestmandarin_train.csv', 'primewords_train.csv'])

In [5]: sentences = df['transcript'].tolist()

In [8]: with open('/Users/rmorais/Downloads/sentences-zh-cn-1400k.txt') as fin:
   ...:     zh = fin.readlines()
   ...:
   ...:

In [26]: import unicodedata as ud

In [39]: import regex as re

In [42]: zh = [re.sub(r'[^\p{Letter}]', ' ', s) for s in zh]

In [43]: sentences = [re.sub(r'[^\p{Letter}]', ' ', s) for s in sentences]

In [44]: sentences += zh

In [45]: sentences = [s.replace(' ', '') for s in sentences]

In [46]: sentences = [' '.join(s) for s in sentences]

In [49]: with open('zh_chars.txt', 'w') as fout:
    ...:     fout.write('\n'.join(sentences))
    ...:

In [50]: !lmplz --order 3 --text zh_chars.txt --arpa zh.arpa

In [51]: !build_binary trie zh.arpa zh.binary

In [52]: !~/Development/tensorflow/bazel-bin/native_client/generate_trie data/alphabet.txt zh.binary zh.trie
```


### Byte Error Rate patch

```diff
diff --git a/bin/run-ldc93s1.sh b/bin/run-ldc93s1.sh
index 2454ac7..6eb8d4e 100755
--- a/bin/run-ldc93s1.sh
+++ b/bin/run-ldc93s1.sh
@@ -25,7 +25,7 @@ python -u DeepSpeech.py --noshow_progressbar \
   --test_files data/ldc93s1/ldc93s1.csv \
   --train_batch_size 1 \
   --test_batch_size 1 \
-  --n_hidden 256 \
-  --epochs 200 \
+  --n_hidden 100 \
+  --epochs 400 \
   --checkpoint_dir "$checkpoint_dir" \
   "$@"
diff --git a/evaluate.py b/evaluate.py
index af46398..0559624 100755
--- a/evaluate.py
+++ b/evaluate.py
@@ -124,21 +124,23 @@ def evaluate(test_csvs, create_model, try_loading):
 
             bar.finish()
 
-            wer, cer, samples = calculate_report(wav_filenames, ground_truths, predictions, losses)
+            wer, cer, ber, samples = calculate_report(wav_filenames, ground_truths, predictions, losses)
             mean_loss = np.mean(losses)
 
             # Take only the first report_count items
             report_samples = itertools.islice(samples, FLAGS.report_count)
 
-            print('Test on %s - WER: %f, CER: %f, loss: %f' %
-                  (dataset, wer, cer, mean_loss))
+            print('Test on %s - WER: %f, CER: %f, BER: %f, loss: %f' %
+                  (dataset, wer, cer, ber, mean_loss))
             print('-' * 80)
             for sample in report_samples:
-                print('WER: %f, CER: %f, loss: %f' %
-                      (sample.wer, sample.cer, sample.loss))
+                print('WER: %f, CER: %f, BER: %f, loss: %f' %
+                      (sample.wer, sample.cer, sample.ber, sample.loss))
                 print(' - wav: file://%s' % sample.wav_filename)
-                print(' - src: "%s"' % sample.src)
-                print(' - res: "%s"' % sample.res)
+                print(' - src: %s' % sample.src)
+                print(' - src_d: "%s"' % sample.src_d)
+                print(' - res: %s' % sample.res)
+                print(' - res_d: "%s"' % sample.res_d)
                 print('-' * 80)
 
             return samples
diff --git a/util/evaluate_tools.py b/util/evaluate_tools.py
index ed69578..1d6db78 100644
--- a/util/evaluate_tools.py
+++ b/util/evaluate_tools.py
@@ -26,28 +26,43 @@ def wer_cer_batch(samples):
     """
     wer = sum(s.word_distance for s in samples) / sum(s.word_length for s in samples)
     cer = sum(s.char_distance for s in samples) / sum(s.char_length for s in samples)
+    ber = sum(s.byte_distance for s in samples) / sum(s.byte_length for s in samples)
 
     wer = min(wer, 1.0)
     cer = min(cer, 1.0)
+    ber = min(ber, 1.0)
 
-    return wer, cer
+    return wer, cer, ber
 
 
 def process_decode_result(item):
     wav_filename, ground_truth, prediction, loss = item
-    char_distance = levenshtein(ground_truth, prediction)
-    char_length = len(ground_truth)
-    word_distance = levenshtein(ground_truth.split(), prediction.split())
-    word_length = len(ground_truth.split())
+    byte_distance = levenshtein(ground_truth, prediction)
+    byte_length = len(ground_truth)
+
+    ground_truth_d = ground_truth.decode('utf8', errors='replace')
+    prediction_d = prediction.decode('utf8', errors='replace')
+
+    char_distance = levenshtein(ground_truth_d, prediction_d)
+    char_length = len(ground_truth_d)
+
+    word_distance = levenshtein(ground_truth_d.split(), prediction_d.split())
+    word_length = len(ground_truth_d.split())
+
     return AttrDict({
         'wav_filename': wav_filename,
         'src': ground_truth,
+        'src_d': ground_truth_d,
         'res': prediction,
+        'res_d': prediction_d,
         'loss': loss,
+        'byte_distance': byte_distance,
+        'byte_length': byte_length,
         'char_distance': char_distance,
         'char_length': char_length,
         'word_distance': word_distance,
         'word_length': word_length,
+        'ber': byte_distance / byte_length,
         'cer': char_distance / char_length,
         'wer': word_distance / word_length,
     })
@@ -62,7 +77,7 @@ def calculate_report(wav_filenames, labels, decodings, losses):
     samples = pmap(process_decode_result, zip(wav_filenames, labels, decodings, losses))
 
     # Getting the WER and CER from the accumulated edit distances and lengths
-    samples_wer, samples_cer = wer_cer_batch(samples)
+    samples_wer, samples_cer, samples_ber = wer_cer_batch(samples)
 
     # Order the remaining items by their loss (lowest loss on top)
     samples.sort(key=lambda s: s.loss)
@@ -70,4 +85,4 @@ def calculate_report(wav_filenames, labels, decodings, losses):
     # Then order by WER (highest WER on top)
     samples.sort(key=lambda s: s.wer, reverse=True)
 
-    return samples_wer, samples_cer, samples
+    return samples_wer, samples_cer, samples_ber, samples
```