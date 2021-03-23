# Problem
When writing code, it is important to keep your environment clean and organized by making use of enters and comments. The browser does not need any of these, since it reads everything that comes one another. The less lines your code has, the faster the application!

# Solution
To solve this problem I use NPM Compression. I read the documentation and watched this tutorial [video](https://www.youtube.com/watch?v=jZ6x5Ab7Bgc).

**This is the code I wrote**
``javascript
const compression = require('compression')

//Code that minifies files
app.use(compression({
  level: 6,
  threshold: 0,
  filter: (req, res) => {
    if (req.header['x-no-compression']) {
      return false
    }
    return compression.filter(req, res)
  },
}))
``

After installing the npm package, we need to require it in our script (line 1). After that, we want to use this compression module as middleware (line 4). We can initialize a compress function in app.use. We have a few options to customize the compression. For example, we can give a level which decides how much the compression must be (level 9 being the highest). We can also tell the module how big files must be to compress and decide what to do based on http headers.

### Sources
npm: compression. (2019, 18 maart). Npm. https://www.npmjs.com/package/compression

yoursTRULY. (2020, 31 augustus). How to use compression in nodejs to make it faster and smaller by at least 10 times. YouTube. https://www.youtube.com/watch?v=jZ6x5Ab7Bgc