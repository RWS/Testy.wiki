-There should be some **documentation** with examples on how Searchtypes work. e.g. When you use both _SearchType.DEEP_CHILD_NODE_OR_SELF, SearchType.EQUALS_ what is the resulted xpath.

- I would like to create custom metodhs for building xpaths like this:
# _public <T extends myWebLocator> T getFollowingSibling() {_
#     _return (T) new myWebLocator(this).setElPath("/following-sibling::*");_
#   _}_
in order to modify the xpath of myWebLocator. Now the new xpath is not added to the path of myWebLocator.