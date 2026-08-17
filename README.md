[README_session6.md](https://github.com/user-attachments/files/31147472/README_session6.md)
# Session 6 Python Assignment

This README contains the exercises and code from `session_6_Assignment.ipynb`.

1.
Create a Python dictionary called insta_followers that stores the number of followers for 5 Instagram influencers (use their usernames as keys and follower counts as values). Print the dictionary.

### Exercise 1

```python
insta_followers = {
    "ashish-chanchalani" : "17.1m",
    "bhuvan-bam" : "20.7m",
    "sufitramp":"1.6m",
    "kullu" : "665k",
    "swarali.ai" : "165k"
}
print(type(insta_followers), inata_followers)
```

### Exercise 2

```python
print(insta_followers["ashish-chanchalani"])
print(insta_followers["bhuvan-bam"])
print(insta_followers["sufitramp"])
print(insta_followers["kullu"])
print(insta_followers["swarali.ai"])
```

2.)
Add a new influencer to your insta_followers dictionary and update the follower count for one existing influencer. Then, delete one influencer from the dictionary and print the updated dictionary.

### Exercise 3

```python
insta_followers["samay-raina"] = "11.8M" #this is one direct method to add another key and its value
insta_followers.update({"tanmay-bhatt" : "2.1M"}) #and this is a dict. method for add a new key and its value to the dict.
insta_followers["bhuvan-bam"] = "21M"
insta_followers.pop("kullu")
print(insta_followers)
```

Q.3)
Given a dictionary called food_prices with 5 Zomato food items as keys and their prices as values, write code to display all items that cost more than ₹200.

### Exercise 4

```python
food_prices = {
    "pizza" : "200rs",
    "dhosa" : "250rs",
    "panipuri" : "100rs",
    "paneer-tikka": "300rs",
    "chole-kulche": "350rs"
}
new_dict = list(food_prices.items())
print(new_dict[1] )
print(new_dict[3] )
print(new_dict[4] )
```

Q.4)
Create two sets: flipkart_users and myntra_users, each containing 5 unique usernames. Find and print the set of users who have accounts on both platforms using set intersection.

### Exercise 5

```python
flipkart_users = {"@anmol", "@ashish", "@fuzail", "@zaid", "sahil" }
myntra_users =  {"@anas","@fuzail", "@zaid", "@ayan", "@sahil"}
print(type(flipkart_users.intersection(myntra_users)))
print(flipkart_users.intersection(myntra_users))
```

Q.5)
Write a function get_unique_artists(spotify_playlist1, spotify_playlist2) that takes two sets of artist names and returns a set of all unique artists across both playlists (set union).<br><br><em><strong>Hint:</strong> Use the union() method or the | operator for sets.</em>

### Exercise 6

```python
spotify_paylist1 = {"arijit-singh", "papon", "mohit-cauhaan", "eminem", "Aatif-aslam"}
spotify_paylist2 = {"arijit-singh", "jubin-nautiyaal", "vishal-dadlaani", "ed-sheeran", "Aatif-aslam"}
print(spotify_paylist1.union(spotify_paylist2))
```
