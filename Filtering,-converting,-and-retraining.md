## **Retraining nets**

Patricia's aggressive net is trained using a multi-step process.

**Step 1:** Train a regular neural network to be as strong as possible, in the usual manner.

**Step 2:** Grab a subset of positions that fit a certain criteria. In Patricia's case, it's "be down in material but have compensation".

**Step 3:** Continue training the network in Step 1, this time on the new data at a much lower learning rate. You can do this with the `trainer.load_checkpoint()` function in [Bullet](https://github.com/jw1912/bullet).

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



***


## Full Descriptions of Patricia's filtering algorithms:

`position_filter_1`: Saves positions with general compensation - i.e. being down significantly in material yet still having at least a playable position. (Note: I currently do not recommend using this one.)

`position_filter_2`: Saves positions where one side's king is exposed and under attack by enemy pieces.

`position_filter_3`: Saves positions where one side has a major space advantage.

`position_filter_4`: Saves opposite side castling positions with lots of material on the board and one side attempting a pawn storm.

`position_filter_5`: Saves positions where one side is significantly behind in development.

`position_filter_6`: Saves positions where one side can't castle and has an open king. This is somewhat similar to 2 but doesn't take into account attackers and uses a different method for calculating defensive strength.

`position_filter_7`: Saves positions where many pieces are able to move near, are near, or are pointing at the enemy king. This uses a simple but effective ray calculator instead of a full mobility calculation.

`position_filter_8`: Saves positions where one side has an extremely powerful minor piece that can't be traded off easily. Many such positions result from exchange sacrifices and even if they don't the dominant piece is a long term advantage that often leads to dynamics down the line.

`position_filter_9`: Currently Patricia's best filtering script. It is a fixed version of `position_filter_1` that saves positions where we are doing much better than material balance would suggest.