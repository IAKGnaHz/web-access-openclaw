# Common Commands

## Validate environment

```bash
export WEB_ACCESS_HOME=$PWD/skill
bash "$WEB_ACCESS_HOME/scripts/check-deps.sh"
```

## Create a background tab

```bash
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/new?url=https://example.com"
```

## List tabs

```bash
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/targets"
```

## Read page info

```bash
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/info?target=<TARGET_ID>"
```

## Evaluate DOM

```bash
NO_PROXY=127.0.0.1,localhost curl -s -X POST "http://127.0.0.1:3456/eval?target=<TARGET_ID>" -d 'document.body.innerText.slice(0,1000)'
```

## Scroll

```bash
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/scroll?target=<TARGET_ID>&direction=bottom"
```

## Click an element

```bash
NO_PROXY=127.0.0.1,localhost curl -s -X POST "http://127.0.0.1:3456/click?target=<TARGET_ID>" -d '[data-testid="tweetButtonInline"]'
```
