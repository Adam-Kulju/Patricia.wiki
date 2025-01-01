## **Retraining nets**

Patricia's aggressive net is trained using a multi-step process.

**Step 1:** Train a regular neural network to be as strong as possible, in the usual manner.

**Step 2:** Grab a subset of positions that fit a certain criteria. In Patricia's case, it's "be down in material but have compensation".

**Step 3:** Continue training the network in Step 1, this time on the new data at a much lower learning rate. You can do this with the `--resume` function in [Bullet](https://github.com/jw1912/bullet).

For Patricia, I found that the best learning rate to use for retraining was `0.00000075`, though this varies from dataset to dataset. An approximation can be done empirically by retraining on ever larger LRs until you reach a satisfactory balance between style gain and Elo loss

Theoretically this doesn't just work for aggression; I see no reason why you couldn't filter positions based on "one side has a significant space advantage and won" to create an engine that grabs as much space as possible. I have yet to test it in theory, though.

Patricia's filtered data can be found here: https://www.kaggle.com/datasets/adamkulju/patricia-filtered-data-v2


***





## **Filtering and Converting Algorithms:**

Patricia features nine filtering algorithms, but results have been by far the best with the 9th one (found in `utils/position_filter_9.cpp`). To build and run it:

```
clang++ position_filter_9.cpp -o a -Ofast -march=native
./a [input text file] [output text file]
```

Do note that these filters only work for text files, meaning that if you want to filter a dataset of .bin format, you'll need to convert it back to text form first.

Patricia has a converter tool to convert Bulletformat data (but not other types of data) to plain text data. To build and run it:

```
clang++ converter.cpp -o a -Ofast -march=native
./a [input .bin file] [output text file]
```

Keep in mind that text files take up more space than .bin files so ensure your computer has enough storage space to handle it.


