this project based on https://github.com/LoveDaisy/tetris_game

# 추가 및 변경 사항
## 5개의 도형으로 변환
shapeCoord에 정의된 2차원의 좌표 하나의 칸으로 이루오록으을, 4개의 칸에서 5개의 칸이 하나의 블록으로 이루어진 배열로 변환하였습니다.

    shapeCoord = (
        ((0, 0), (0, 0), (0, 0), (0, 0)),
        ((0, -1), (0, 0), (0, 1), (0, 2),(0,-2)),
        ((0, 0), (0, -1), (1, 0), (1, -1),(-1, 0)),
        ((-1, 0), (0, 0), (1, 0), (2, 0),(0, 1)),
        ((0, -1), (0, 0), (0, 1), (1, 0),(-1, 0)),
        ((0, 0), (0, -1), (1, 0), (1, -1),(2, 0)),
        ((0, 0), (1, 0), (-1, 0), (1, 1),(-1, -1)),
        ((0, 0), (0, -1), (0, 1), (1, 1),(1, -1)),
        ((0, 1), (0, 0), (1, 0), (1, -1),(2, -1)),
    )
## 랜덤색변경
기존의 리스트형 8가지의 색 헥사 값 중 하나를 랜덤으로 출력하는 코드를
난수 범위를 지정하여 16진수로 받아들이는 코드로 변경하였습니다.
def drawSquare(painter, x, y, val, s):

    if val == 0:
        return

    r = lambda: random.randint(0,255)
    colorTable = '#%02X%02X%02X' % (r(),r(),r())

    color = QColor(colorTable)
    painter.fillRect(x + 1, y + 1, s - 2, s - 2, color)

    painter.setPen(color.lighter())
    painter.drawLine(x, y + s - 1, x, y)
    painter.drawLine(x, y, x + s - 1, y)

    painter.setPen(color.darker())
    painter.drawLine(x + 1, y + s - 1, x + s - 1, y + s - 1)
    painter.drawLine(x + s - 1, y + s - 1, x + s - 1, y + 1)

## 도형회전
기존의 도형은 4칸이 하나의 블록으로 구성되어있지만 
새로운 도형은 5칸이 하나의 블록으로 구성 되어 있기 때문에 도형 회전 코드를 수정합니다.

해당 위치 : model.py 파일의  def getRotatedOffsets(self, direction):
 def __init__(self, shape=0):
        self.shape = shape

    def getRotatedOffsets(self, direction):
        tmpCoords = Shape.shapeCoord[self.shape]
        if direction == 0 or self.shape == Shape.shapeT:
            return ((x, y) for x, y in tmpCoords)

        if direction == 1:
            return ((-y, x) for x, y in tmpCoords)

        if direction == 2:
            if self.shape in (Shape.shapeI, Shape.shapeS):
                return ((x, y) for x, y in tmpCoords)
            else:
                return ((-x, -y) for x, y in tmpCoords)

        if direction == 3:
            if self.shape in (Shape.shapeI, Shape.shapeS):
                return ((-y, x) for x, y in tmpCoords)
            else:
                return ((y, -x) for x, y in tmpCoords)       

## 키 변경
도형을 밑으로 DROP하는키가 SPACE에서 ↓로 도형회전 키 ↑에서 SPACE로 변경하여 조작의 편의성 개선 

## 속도조절
AI가아닌 사람이 플레이하기에 너무 빠른 게임속도 적당한 속도로 조정
## 각종 오류
코드추가와 기능추가로 일어난 오류수정 및 코드 변경


