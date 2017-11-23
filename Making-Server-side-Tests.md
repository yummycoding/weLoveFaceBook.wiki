# Server Side Tests

## Unit Test

We use mocha as testing framework of our project. For detail information about mocha, visit [here](https://mochajs.org). We use [superTest](https://www.npmjs.com/package/supertest) and [should](https://www.npmjs.com/package/should) as our assertion library.

Test commands: `npm test`

Here is an example of using mocha programmatically:

```javascript
var should = require('should');
var supertest = require('supertest');
var server = supertest.agent("http://localhost:3000");

//Testing the newPost API
describe('Test the APIs in post', function() {
    it('should list all posts on get method', function(done){
       server
       .get('/posts/allPosts')
       .end(function(err, res) {
           res.status.should.equal(200);
           res.body.success.should.equal(true);
           done();
       });
    });
```

## Integration Tests

### Routes and Controllers

To test routes and controllers together it's necessary to issue requests and read the responses.

Currently using SuperTest, some examples will follow soon.

### Database

My integration interacts with database, it is necessary to return my collections to a zero state.

This can remove all entries from an existing collection:

```javascript
describe('tests', function(){
    beforeEach(function(){
        return Model.remove({}).exec();
    });
});
``` 