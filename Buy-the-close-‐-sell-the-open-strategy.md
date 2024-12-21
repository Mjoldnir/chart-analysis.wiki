# Buy the close - sell the open strategy

    # Conditional Strategy: Skip trades when:
    # Condition1: Previous close is above the Bollinger Upper Band


# data['Condition2'] = (data['Close'] < data['Rolling Mean']) & (data['Gain (Close to Open)'].shift(1) > 20)

It seems like if we have a large gain under the SMA then the day after we have a large negative gap down, we should not buy close and sell open. In fact we should sell short! THIS SEEMS TO BE A VERY ROBUST SIGNAL


![Screenshot 2024-12-20 at 7 46 19 PM](https://github.com/user-attachments/assets/ef29b6e4-82d5-48b2-abc9-439665d43c77)
