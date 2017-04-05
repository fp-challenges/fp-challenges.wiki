# Discussion - Item Priority

[See here for details on the challenge](https://github.com/fp-challenges/fp-challenges/tree/master/problems/2017-03-23-item-priority).

We received a variety of answers for this 1st challenge of ours. Let's talk about each one.

## First Solution - Write to another variable

Here was a first pass at it that a variety of folks had. First let's take a look:

```
const R = require('ramda');

exports.default = function(items, categories) {
  let actualMovie = items[0];
  R.find(
      function(category) {
        let foundMovie = R.find(
            function(movie) {
              return movie.category === category;
            })(items);
        actualMovie = foundMovie || actualMovie;
        return foundMovie !== undefined;
      }
  )(categories);

  return movie;
};
```

This works. It's the rough equivalent of performing two `for (...)` loops. From a functional perspective, something feels funny here. Why do we ignore the results of `R.find`? It's odd that we discard this and then save it somewhere else. What else can we do?

## Second Solution - Look for first important categories, then the corresponding item.

Similar solutions submitted by [@oddmage](https://github.com/oddmage) and [@bmatto](https://github.com/bmatto).

```
const R = require('ramda');

exports.default = function(items, categories) {
  const findFirstListing = function(category) {
      return R.find(function (movie) {
          return R.propEq('category', category)(movie);
      })(items);
  };

  const findFirstUsedCategory = R.find(findFirstListing);

  const decideTheUndecided = function(movie) {
      return movie || items[0];
  };

  return R.compose(decideTheUndecided, findFirstListing, findFirstUsedCategory)(categories);
};
```

In this solution, we're finding the first movie that matches an important category. We then select the first movie which matches this category. If we haven't found any movies as a result, we then return the first movie in the list. 

This is interesting for two reasons:

1. We compose all of the functions together to find our results. So each step is small and focuses on one item.
1. We reuse the `findFirstListing` function multiple times (to define the `findFirstUsedCategory` function as well as searching for the first movie listing).

## Third Solution - Sort out the highest matching category

Submitted by [@rakis](https://github.com/rakis).

```
const R = require('ramda');

exports.default = function(items, categories) {
 const byCategory = R.sortBy(item => categories.indexOf(item.category));

 const onlyPreferred = R.filter(item => R.gt(categories.indexOf(item.category), -1));
   
 const firstItem = R.compose(R.head, byCategory, onlyPreferred);

 return firstItem(items);
}
```

This solution takes the approach of attempting to sort the items by category order, and selecting the highest preferred item. First, we filter out any items which don't have a matching category. We then sort those remaining items by the order of the categories in the list. Finally, we take the head element of the remaining list.

@rakis mentioned that this contains a flaw - When no movie can be found, the 1st movie is not always returned. It's a relatively minor fix, but something to bear in mind with this answer.

## Fourth Solution - Group Items via Category

Submitted by [@pseudoramble](https://github.com/pseudoramble).

```
const _ = require('lodash');

const byCategory = item => item.category;

exports.default = function(items, categories) {
  const byCategories = _.groupBy(items, byCategory);
  const foundMovie = _.reduce(categories, (result, current) =>
    result ? result : byCategories[current] ? byCategories[current][0] : null
  , null);

  return foundMovie || _.head(items);
}
```

So, what happens here? first, we use lodash's `groupBy` function to organize them by their category. This is essentially a map of categoryName -> [items] (ex: `'Horror': [{ title: 'One' }, ...]`). Next, we go through each category and see if it exists in our grouping. If it does, we take the 1st element from the list. If we already found an answer, we use that. Lastly, if we didn't find anything in our search, we select the 1st item in the items list.

Have another answer? Send it along to us! And be sure to check out our other challenges.

Thanks!