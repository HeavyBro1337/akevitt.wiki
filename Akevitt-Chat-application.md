# Introduction

In this chapter, we involve `MessagePlugin` in use. In order to use it, you generally want to use `akevitt.FetchPluginUnsafe[T](engine)` over `akevitt.FetchPlugin[T](engine)`, because it panics only when it is not included in the engine and no need to handle errors. Use the example game as we did in previous chapter.